# AI, Machine Learning, Deep Learning and Modern LLM Systems

## A practical scientist's study guide for a software engineer

**Audience:** A software engineer with around five years of experience
who is learning AI/ML.\
**Goal:** Build a connected mental model---from data and learning,
through neural networks and transformers, to RAG, MCP and
agents---without treating the topics as disconnected definitions.

------------------------------------------------------------------------

# 0. How to use this guide

AI has many layers. The easiest way to avoid confusion is to keep
asking:

1.  **What is the input?** Data, text, an image, a database row, or a
    user request?
2.  **What is being learned or computed?** A statistical pattern, a
    vector, an attention score, or a tool result?
3.  **Where does the knowledge live?** In model parameters, a document
    store, a SQL database, or an external system?
4.  **What is the output?** A prediction, generated text, retrieved
    evidence, or an action?

We will use one running example: an e-commerce application. A customer
searches for jogging shoes, the application understands their meaning,
retrieves relevant products, and explains its recommendations. We will
also use familiar software-engineering concepts such as APIs, services,
databases, and request pipelines.

> **Important distinction:** An LLM does not automatically know your
> company's current data. Its trained parameters contain learned
> statistical patterns. RAG and tools let an application supply fresh,
> private, or external information at runtime.

------------------------------------------------------------------------

# 1. What is AI, ML and Deep Learning?

## 1.1 Artificial Intelligence (AI)

**Artificial Intelligence** is the broad field of building computer
systems that perform tasks that normally require aspects of human
intelligence.

Examples of tasks:
- Understanding language.
- Recognising objects in
images.
- Planning a route.
- Recommending a product.
- Detecting
suspicious transactions.
- Translating one language into another. -
Answering questions and using software tools.

AI does not necessarily mean a human-like brain. A rule-based program
can be considered an AI system even if it has no learning process.

For example, a simple fraud rule:

``` text
IF transaction_amount > 100000
AND country != customer's usual_country
THEN flag_for_review
```

This is a manually designed rule. It is an AI-style decision system, but
it is not necessarily machine learning.

## 1.2 Machine Learning (ML)

**Machine Learning is a part of AI in which a system learns patterns
from examples instead of relying only on rules explicitly written by a
programmer.**

Imagine that you want to detect fraudulent transactions.

A traditional rule-based approach asks an engineer to write rules:

``` text
if amount > threshold:
    flag_transaction()
```

But fraud is complicated. A high-value transaction may be legitimate; a
small transaction may be fraudulent. Instead, you collect historical
examples containing information such as:
- Transaction amount.
- Time of
transaction.
- Merchant category.
- Country.
- Device information. -
Whether the transaction was later confirmed as fraud.

An ML algorithm studies the examples and learns a mathematical function
that estimates the probability of fraud.

A simplified view:

``` text
Historical examples
       |
       v
  ML algorithm
       |
       v
 Trained model
       |
       v
New transaction ---> predicted fraud probability
```

The model is not memorising a list of every possible transaction. It is
adjusting internal numerical values so that its predictions fit patterns
in the training examples and generalise to new examples.

## 1.3 Deep Learning (DL)

**Deep Learning is a subfield of machine learning that uses neural
networks with multiple layers to learn complex patterns.**

A traditional ML model may depend on features selected by a human. For
example, an engineer might calculate:
- Average transaction value. -
Number of transactions in the last hour.
- Distance from the customer's
normal location.

A deep neural network can learn useful representations from large
amounts of raw or lightly processed data. In image recognition, early
layers may learn edges and textures; later layers may combine them into
shapes and objects.

The word *deep* refers mainly to the network having multiple
computational layers---not to the system having human-like
understanding.

## 1.4 Relationship between the three

``` text
+--------------------------------------------------+
|              ARTIFICIAL INTELLIGENCE             |
|                                                  |
|   Rule-based systems, search, planning, ML, etc. |
|                                                  |
|       +-------------------------------+          |
|       |       MACHINE LEARNING        |          |
|       |                               |          |
|       |   Decision trees, regression, |          |
|       |   clustering, neural networks|          |
|       |                               |          |
|       |      +----------------+       |          |
|       |      | DEEP LEARNING  |       |          |
|       |      |                |       |          |
|       |      | Deep neural    |       |          |
|       |      | networks,      |       |          |
|       |      | transformers   |       |          |
|       |      +----------------+       |          |
|       +-------------------------------+          |
+--------------------------------------------------+
```

  -----------------------------------------------------------------------
  Term                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  AI                      Broad goal of           A chess-playing program
                          intelligent computer    
                          behaviour               

  ML                      Learns patterns from    Predicting fraud from
                          examples                transaction history

  Deep Learning           ML using multi-layer    Recognising objects in
                          neural networks         photographs

  LLM                     A language model,       Generating an answer
                          usually based on deep   from a text prompt
                          learning                
  -----------------------------------------------------------------------

**Remember:** Every deep-learning system is an ML system, and ML is part
of AI. But not every AI system uses ML, and not every ML system uses
deep learning.

------------------------------------------------------------------------

# 2. How does training happen? Data → patterns → model

## 2.1 What does it mean for a model to learn?

Suppose we want to predict a house price. We have examples:

    Area (sq ft)   Bedrooms   Price (₹ lakh)
  -------------- ---------- ----------------
             800          1               35
           1,000          2               48
           1,200          2               56
           1,500          3               72

We want a system to estimate the price of a house it has never seen.

The training process is roughly:

1.  Collect examples.
2.  Clean and prepare the data.
3.  Choose a model family and learning algorithm.
4.  Give examples to the model.
5.  The model makes predictions.
6.  Compare predictions with the expected answers.
7.  Calculate an error (loss).
8.  Adjust the model's parameters to reduce that error.
9.  Repeat many times.
10. Evaluate the trained model on examples it did not train on.

``` text
        TRAINING DATA
   (examples and, sometimes,
     their correct answers)
             |
             v
     Data preparation
             |
             v
      Learning algorithm
             |
             v
   Model with initial parameters
             |
             v
       Make predictions
             |
             v
  Compare prediction with target
             |
             v
        Calculate loss
             |
             v
   Adjust parameters (optimise)
             |
             +------ repeat many times
             |
             v
        Trained model
             |
             v
    Evaluate on unseen data
```

## 2.2 Data, patterns and a model are different things

-   **Data:** The examples supplied to the learning process.
-   **Pattern:** A regularity the algorithm can capture, such as larger
    homes tending to cost more.
-   **Model:** The mathematical function that represents the learned
    relationship.
-   **Parameters:** Numerical values inside the model that are adjusted
    during training.
-   **Training algorithm:** The procedure that changes those parameters
    to improve performance.

A framework such as PyTorch or TensorFlow is not itself the learned
model. It is a software toolkit that helps engineers define, train, and
run models.

A useful analogy:
- Data is the collection of practice questions.
- The
learning algorithm is the study procedure.
- Parameters are the model's
adjustable internal settings.
- The trained model is the result of
learning.
- The framework is the toolkit used to build and train it.

## 2.3 Training, validation and test data

A model can appear excellent if you evaluate it only on examples it has
already seen. This is similar to memorising exam answers instead of
learning the subject.

So data is often separated into:

-   **Training set:** Used to update model parameters.
-   **Validation set:** Used during development to compare choices, tune
    settings, and detect overfitting.
-   **Test set:** Held back for a final, relatively unbiased evaluation.

A common split might be 80% training, 10% validation, and 10% test, but
the right split depends on the data and task. Time-series data, for
example, often needs chronological splitting.

## 2.4 Overfitting and underfitting

**Underfitting:** The model is too simple, poorly trained, or missing
useful information. It performs badly even on training data.

**Overfitting:** The model learns the training examples too
specifically, including accidental noise. It performs well on training
data but poorly on new data.

``` text
Error
 ^
 |  Underfit       Good fit        Overfit
 |   ______         ___             _/\_
 |  /      \       /   \           /    \
 |_/        \_____/     \_________/      \__
 +------------------------------------------------>
                  Model complexity

Conceptual illustration only: actual learning curves depend on the task.
```

The goal is not to memorise the training set. It is to learn patterns
that generalise.

------------------------------------------------------------------------

# 3. Neural networks: neurons, weights, forward propagation, loss and backpropagation

## 3.1 What is a neural network?

A **neural network** is a mathematical model made of connected
computational units, commonly called neurons. Each unit receives
numbers, performs a weighted calculation, applies a function, and passes
a result to the next layer.

The name is inspired by biological neurons, but an artificial neuron is
a mathematical operation---not a realistic copy of a brain cell.

A basic network has:
- **Input layer:** Receives the input features. -
**Hidden layers:** Transform the information.
- **Output layer:**
Produces a prediction.

``` text
Input layer       Hidden layer        Output layer

  Area  -------->  ( neuron )  ----\
                                    \
  Rooms -------->  ( neuron ) -------> ( Price )
                                    /
  Location ----->  ( neuron )  ----/
```

Real networks can have many more neurons and layers, with connections
between them arranged in different ways.

## 3.2 What is a neuron doing?

A simple artificial neuron calculates:

\[ z = w_1x_1 + w_2x_2 + `\cdots`{=tex}+ w_nx_n + b \]

Then it applies an activation function:

\[ a = f(z) \]

Where:
- (x_i): an input number.
- (w_i): the weight associated with
that input.
- (b): bias, another adjustable number.
- (f): activation
function.
- (a): output of the neuron.

Example:

``` text
x1 = 2, x2 = 3
w1 = 0.5, w2 = 0.2
bias = 0.1

z = (2 × 0.5) + (3 × 0.2) + 0.1
z = 1.0 + 0.6 + 0.1
z = 1.7
```

The activation function transforms 1.7 into the neuron's output.

## 3.3 What are weights?

**Weights determine how strongly an input contributes to a neuron's
calculation.**

A large positive weight increases the influence of an input in a
positive direction. A negative weight pushes the calculation in the
opposite direction. A weight close to zero means that input has little
influence in that particular calculation.

Weights are learned during training. Engineers usually do not manually
choose billions of weights in a modern neural network.

A weight is not a human-readable rule. A single weight rarely means
something clear such as "likes Nike". Meaning is distributed across many
parameters and activations.

## 3.4 What is bias?

Bias is an adjustable value added to the weighted sum. It allows a
neuron to shift its output rather than forcing the calculation to pass
through zero.

Think of a line:

\[ y = wx + b \]

-   \(w\) controls its slope.
-   \(b\) controls its vertical offset.

Neural networks use many such calculations, composed across layers.

## 3.5 Activation functions

Without suitable nonlinear activation functions, stacking many linear
layers would still behave like one linear transformation. Nonlinearity
allows networks to represent more complex relationships.

Common activation functions:

-   **ReLU:** (f(x)=`\max`{=tex}(0,x)). Negative values become zero;
    positive values remain.
-   **Sigmoid:** Maps a number to a value between 0 and 1. Historically
    common for binary probabilities and gates.
-   **Tanh:** Maps values to between -1 and 1.
-   **GELU:** A smooth activation commonly used in transformer
    architectures.

## 3.6 Forward propagation

**Forward propagation** means passing input through the network from the
input layer to the output layer to calculate a prediction.

Example: predicting whether a transaction is suspicious.

``` text
Transaction features
(amount, country, device)
          |
          v
     Input values
          |
          v
   Hidden layer 1
   weighted sums +
   activation
          |
          v
   Hidden layer 2
   weighted sums +
   activation
          |
          v
     Output layer
          |
          v
  Fraud probability = 0.82
```

The number 0.82 is the model's output for this example. Whether it
should be treated as a probability depends on the model, calibration,
and output design.

## 3.7 What is loss?

A **loss function** measures how far a model's prediction is from the
target according to a chosen mathematical definition.

For a house-price example:
- Actual price: ₹50 lakh.
- Predicted price:
₹56 lakh.
- Error: ₹6 lakh.

A simple squared-error loss for one example is:

\[ L = (y\_{`\text{actual}`{=tex}}
- y\_{`\text{predicted}`{=tex}})\^2
\]

\[ L = (50
- 56)\^2 = 36 \]

The units here are squared lakh units. This loss penalises larger errors
more strongly than smaller errors.

For classification, a common loss is **cross-entropy loss**, which
penalises assigning low probability to the correct class.

Loss is not the same as accuracy:
- Loss measures a numerical penalty. -
Accuracy measures the fraction of predictions that are correct under a
chosen decision rule.

## 3.8 Backpropagation

**Backpropagation** is the procedure used to calculate how each model
parameter contributed to the final loss, using the chain rule from
calculus.

The intuition:

1.  The network makes a prediction using forward propagation.
2.  The loss function measures the error.
3.  Backpropagation calculates gradients: how the loss would change if
    each parameter changed slightly.
4.  An optimiser uses those gradients to update the parameters.

``` text
FORWARD DIRECTION
Input ---> Layer 1 ---> Layer 2 ---> Prediction
                                      |
                                      v
                                    Loss

BACKWARD DIRECTION
Input <--- Layer 1 <--- Layer 2 <--- Loss gradient
           gradients flow backwards
```

The arrows in the backward direction represent gradient calculations,
not the original data travelling backwards.

## 3.9 Gradient descent and learning rate

A gradient tells us the direction in which a parameter would increase
the loss most rapidly. To reduce loss, a basic gradient-descent update
moves in the opposite direction:

\[ w\_{`\text{new}`{=tex}} = w\_{`\text{old}`{=tex}} -
`\eta`{=tex}`\frac{\partial L}{\partial w}`{=tex} \]

Where:
- (w) is a parameter.
- (L) is the loss. -
(`\frac{\partial L}{\partial w}`{=tex}) is the gradient. -
(`\eta`{=tex}) is the learning rate.

The **learning rate** controls the size of each update:
- Too high:
updates may overshoot and training may become unstable.
- Too low:
learning may be very slow.
- A suitable value helps training converge.

Optimisers such as SGD and Adam implement parameter-update strategies.
Backpropagation calculates gradients; the optimiser uses them to update
parameters. These are related but distinct steps.

## 3.10 One complete training iteration

``` text
1. Take a batch of training examples
              |
              v
2. Forward propagation
              |
              v
3. Calculate predictions
              |
              v
4. Calculate loss
              |
              v
5. Backpropagation calculates gradients
              |
              v
6. Optimiser updates weights and biases
              |
              v
7. Repeat for many batches and epochs
```

An **epoch** is one complete pass through the training dataset. A
**batch** is a subset of examples processed together. An
**iteration/step** is one parameter-update step (terminology can vary
slightly by training setup).

------------------------------------------------------------------------

# 4. Supervised, unsupervised and self-supervised learning

These terms describe how training signals are obtained.

## 4.1 Labelled data

A **label** is the expected answer attached to a training example.

Example:

  Email text                       Label
  -------------------------------- ----------
  "You won a prize, click here"    Spam
  "Meeting moved to 3 PM"          Not spam
  "Your bank statement is ready"   Not spam

The text is the input; Spam/Not spam is the label.

## 4.2 Supervised learning

In supervised learning, the training examples include inputs and target
labels.

``` text
Input + correct label
        |
        v
     Model
        |
        v
    Prediction
        |
        v
Compare prediction with label
        |
        v
       Loss
        |
        v
Update model
```

Examples:
- Predict house prices using known historical prices. -
Classify a message as spam or not spam.
- Predict whether a customer
will leave a service.

## 4.3 Unlabelled data

Unlabelled data has inputs but no supplied target answer.

Example: thousands of product descriptions with no category labels. An
algorithm may discover groups of similar products.

## 4.4 Unsupervised learning

Unsupervised learning looks for structure in data without supplied
labels.

Common tasks:
- **Clustering:** Group similar customers. -
**Dimensionality reduction:** Represent data with fewer numerical
dimensions while retaining useful structure.
- **Anomaly detection:**
Identify unusual observations, depending on the method.

Unsupervised learning does not mean the computer magically knows the
correct categories. It discovers structures according to an objective or
similarity measure.

## 4.5 Self-supervised learning

Self-supervised learning creates a training target from the data itself.
The data does not need a human to label every example.

This is central to the pretraining of many modern language models.

### Example: "Don't judge a book by its \_\_\_\_\_."

Imagine a sentence:

``` text
Don't judge a book by its cover.
```

A language model can be trained to predict a hidden next token:

``` text
Input:  Don't judge a book by its
Target: cover
```

The original text supplies the answer. The training process does not
need a person to manually label "cover" for every sentence.

For a next-token language model, training examples are made by shifting
the text:

``` text
Input context:       Don't
Target next token:   judge

Input context:       Don't judge
Target next token:   a

Input context:       Don't judge a
Target next token:   book

Input context:       Don't judge a book by its
Target next token:   cover
```

The actual process operates on token IDs, often with many positions
trained in parallel using a causal attention mask.

**Important:** The model learns statistical relationships from the
training text. The sentence alone does not prove that "cover" is the
only possible completion in every context.

## 4.6 Compare the learning styles

  -----------------------------------------------------------------------
  Learning style          Training signal         Example
  ----------------------- ----------------------- -----------------------
  Supervised              Human- or               Spam / not spam
                          process-provided labels 

  Unsupervised            Structure in unlabelled Group similar customers
                          inputs                  

  Self-supervised         Targets generated from  Predict the next token
                          the data itself         

  Reinforcement learning  Rewards from actions    Learn a game-playing
                          and outcomes            strategy
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 5. Reinforcement learning (RL)

## 5.1 The central idea

**Reinforcement learning trains an agent to choose actions in an
environment so as to maximise cumulative reward over time.**

Important terms:
- **Agent:** The decision-making system. -
**Environment:** The world or simulator in which it acts.
- **State:**
Information describing the current situation.
- **Action:** A choice
made by the agent.
- **Reward:** A numerical signal indicating how
desirable an outcome was.
- **Policy:** The agent's strategy for
selecting actions.
- **Episode:** A sequence of interaction that ends at
a terminal condition.

## 5.2 Simple maze example

Imagine a robot in a maze:
- Reaching the exit: +10 reward.
- Hitting a
wall: -2 reward.
- Each unnecessary move: -0.1 reward.

``` text
+----------------------+
| S   .   #   .       |
| #   .   #   .       |
| .   .   .   .   G   |
+----------------------+

S = Start, G = Goal, # = Wall
```

The agent tries actions, observes what happens, receives rewards, and
improves its policy.

The objective is not necessarily to maximise the immediate reward. It
may need to take a small cost now to reach a larger reward later. This
is why RL often considers **cumulative/discounted reward**.

## 5.3 The RL loop

``` text
       +------------------+
       |      Agent       |
       +------------------+
          | action
          v
       +------------------+
       |   Environment    |
       +------------------+
          | next state
          | reward
          +-------------------->
                 Agent updates
                 its policy/value
```

## 5.4 Exploration versus exploitation

-   **Exploration:** Try actions to discover what works.
-   **Exploitation:** Choose actions already believed to work well.

Too much exploration wastes opportunities. Too little exploration can
trap the agent in a mediocre strategy.

## 5.5 Where RL is used

-   Game-playing systems.
-   Robotics and control.
-   Resource allocation and scheduling.
-   Some recommendation and optimisation problems.
-   Training stages for some language-model assistants.

RL is not automatically the best approach for every decision problem. If
labelled examples or ordinary optimisation solve the task, those
approaches may be simpler and more reliable.

------------------------------------------------------------------------

# 6. Reinforcement Learning from Human Feedback (RLHF)

## 6.1 Why is it used?

A language model trained only to predict the next token learns to
continue text plausibly. But a useful assistant should also:
- Follow
instructions.
- Be helpful.
- Avoid harmful assistance.
- Admit
uncertainty.
- Prefer clear and relevant answers.

The next-token objective alone does not directly encode all these
preferences.

**RLHF** is one approach for aligning model behaviour using human
preference feedback.

## 6.2 A simplified RLHF pipeline

``` text
Large text collection
        |
        v
Pretrain language model
(next-token prediction)
        |
        v
Supervised fine-tuning
(human-written examples of good responses)
        |
        v
Collect human preferences
(response A preferred over response B)
        |
        v
Train a reward model
        |
        v
Optimise assistant policy
using a reinforcement-learning method
        |
        v
More preference-aligned model
```

The exact pipeline varies by organisation and model. Modern systems may
use other preference-optimisation methods too; not every model uses this
exact classic RLHF recipe.

## 6.3 Preference example

Question: "Explain dependency injection."

-   Response A: A confusing paragraph with no example.
-   Response B: A clear explanation with a small C# example.

Human reviewers may prefer B. Across many comparisons, a reward model
can learn signals associated with preferred responses. An optimisation
procedure then adjusts the assistant model to produce responses that
score better under that learned preference signal.

**Caution:** Human preference is not the same as objective truth.
Reviewers can disagree, and a reward model can be imperfect. Evaluation
and safety work remain necessary.

------------------------------------------------------------------------

# 7. What is an LLM?

**LLM stands for Large Language Model.** It is a machine-learning model
trained on large amounts of text (and, in some systems, other
modalities) to model language. Many modern LLMs use transformer
architectures.

A typical text-generation LLM: 1. Receives text. 2. Converts text into
token IDs. 3. Converts token IDs into vectors. 4. Processes those
vectors through neural-network layers. 5. Produces scores for possible
next tokens. 6. Selects or samples a token. 7. Repeats until it stops or
reaches a limit.

An LLM is not simply a database of copied answers. Its parameters encode
learned statistical structure, although models can sometimes memorise
fragments of training data.

## 7.1 How does an LLM predict the next token?

Prompt:

``` text
The capital of France is
```

The model calculates a score (logit) for every token in its vocabulary.
A softmax operation can turn those scores into a probability
distribution.

Illustrative probabilities only:

  Candidate next token     Probability
  ---------------------- -------------
  Paris                           0.91
  Lyon                            0.02
  the                             0.01
  other tokens                    0.06

The model may choose "Paris". It then appends that token to the context
and predicts another token.

``` text
Prompt
  |
  v
Tokenize into IDs
  |
  v
Embedding vectors
  |
  v
Transformer layers
  |
  v
Scores for next-token vocabulary
  |
  v
Choose/sample next token
  |
  v
Append token to context
  |
  +------ repeat until stop condition
  |
  v
Generated response
```

The probabilities above are only an illustration. Actual vocabulary
sizes can be very large, and the distribution depends on the full
context and model.

## 7.2 Why does it generate one token at a time?

A standard autoregressive language model is trained to predict the next
token given previous tokens. At inference time, it repeats that
process:
- First token.
- Then the next token given the first.
- Then
the next given the first two.
- And so on.

Some systems use speculative decoding or other optimisations, but the
conceptual generation process remains next-token prediction.

## 7.3 Does next-token prediction mean the model does not reason?

Next-token prediction is the training objective for many LLMs, but the
learned internal computation can support useful capabilities such as
multi-step problem solving, code generation, and structured reasoning.
The objective does not mean the model is merely choosing the most common
word.

However, generated reasoning can still be wrong. Fluent text is not
proof of correctness.

------------------------------------------------------------------------

# 8. Tokens, tokenization and token IDs

## 8.1 What is a token?

A **token** is a unit of text used by a language model. Depending on the
tokenizer, a token may represent:
- A whole word.
- Part of a word. -
Punctuation.
- Whitespace-related text.
- A special control marker.

A token is not necessarily equal to one word or one character.

Example (illustrative only):

``` text
"unbelievable!"
       |
       v
["un", "believ", "able", "!"]
```

A different tokenizer may split the same word differently.

## 8.2 Tokenization

**Tokenization** is the process of converting text into tokens according
to a tokenizer's vocabulary and rules.

Example:

``` text
Text:
"I love machine learning."

Possible tokens:
["I", " love", " machine", " learning", "."]

Token IDs:
[40, 1289, 9123, 4672, 13]
```

The IDs above are invented for illustration; actual IDs depend on the
tokenizer.

## 8.3 Why token IDs?

Neural networks perform numerical operations. They cannot directly
process a string such as `"machine"` as a mathematical vector.

So: 1. Tokenizer splits the text. 2. Each token maps to an integer ID.
3. The model uses that ID to look up a learned embedding vector.

``` text
"Hello world"
      |
      v
["Hello", " world"]
      |
      v
[15496, 995]       (illustrative IDs)
      |
      v
Embedding lookup
      |
      v
Two numerical vectors
```

## 8.4 Special tokens

Models may use special tokens to mark:
- Start or end of a message. -
End of an assistant turn.
- Tool invocation.
- Image, audio, or other
modality boundaries.
- Structured sections or control information.

These markers are part of the model's input/output format. They are not
ordinary words.

------------------------------------------------------------------------

# 9. Context window

A **context window** is the maximum amount of token context a model can
process for a particular request, including relevant input and generated
output according to that model's rules.

Think of it as the model's working context for one inference operation.

Example:

``` text
Context window
+-----------------------------------------------+
| System instructions                           |
| Conversation history                          |
| Current user question                         |
| Retrieved RAG passages                        |
| Tool results                                   |
| Space reserved/used for generated answer      |
+-----------------------------------------------+
```

If the context limit is exceeded, the application or model-serving
system may need to:
- Remove or summarise older conversation history. -
Retrieve only the most relevant documents.
- Reduce the amount of tool
output.
- Shorten the response.

**Context window is not the same as long-term memory.** A model may not
retain a conversation after the request ends unless an application
stores and supplies relevant information later.

Also distinguish:
- **Context length:** How many tokens can fit in the
model's context.
- **Training data:** The examples used to train the
model.
- **Model parameters:** Learned numerical values.
- **Application
memory:** Data deliberately stored by the surrounding software.

------------------------------------------------------------------------

# 10. What is GPT?

**GPT stands for Generative Pre-trained Transformer.**

-   **Generative:** Produces content, such as text.
-   **Pre-trained:** First trained on a broad dataset before possible
    later adaptation.
-   **Transformer:** Uses the transformer neural-network architecture.

GPT is a family/name associated with OpenAI language models. The term
describes a model approach, not a universal name for every LLM.

A simplified GPT workflow:

``` text
Text corpus
    |
    v
Tokenization
    |
    v
Pretraining:
predict next token
    |
    v
Base pretrained model
    |
    v
Instruction / preference
training and other adaptation
    |
    v
Assistant model
    |
    v
User prompt ---> generated tokens
```

Different GPT generations and deployments can differ in architecture
details, training data, capabilities, modalities, context length, safety
techniques, and serving optimisations.

## 10.1 How are GPT models evaluated over time?

A newer model is not judged only by whether it writes more fluent text.
Evaluation commonly uses several kinds of tests:

  -----------------------------------------------------------------------
  Evaluation area         What it measures        Example
  ----------------------- ----------------------- -----------------------
  Knowledge               Correct answers to      Science or history
                          factual questions       questions

  Reasoning               Multi-step problem      Logic and maths tasks
                          solving                 

  Coding                  Ability to write, debug Unit tests or
                          and explain code        programming benchmarks

  Instruction following   Whether it obeys        Return valid JSON only
                          constraints             

  Tool use                Whether it selects and  Retrieve an issue from
                          uses tools correctly    GitHub

  Multilingual            Performance across      Translation and QA
                          languages               

  Safety                  Resistance to harmful   Safety evaluations
                          or disallowed outputs   

  Reliability             Consistency and         Repeated tests,
                          calibration             uncertainty

  Latency/cost            Practical serving       Time and cost per
                          efficiency              request
  -----------------------------------------------------------------------

### Benchmark scores are not the whole story

A benchmark is a test set or evaluation procedure. It can be useful,
but:
- A model may perform well on a benchmark and poorly on your
application.
- Training data contamination can inflate scores.
- A
benchmark may not reflect real user needs.
- Evaluation should include
human review and task-specific tests.

For a .NET application, a useful evaluation set might contain 200 real
or carefully written questions and expected outcomes. Measure answer
correctness, citation accuracy, tool-call correctness, latency, and
cost---not just whether the response sounds good.

------------------------------------------------------------------------

# 11. Vectors and vector embeddings

## 11.1 What is a vector?

A vector is an ordered list of numbers.

Example:

\[ v = \[0.2,; 0.8,; -0.1,; 0.5\] \]

In programming terms, you can think of it as a numeric array:

``` csharp
float[] vector = [0.2f, 0.8f, -0.1f, 0.5f];
```

A vector can represent a point or direction in a mathematical space.

## 11.2 What is an embedding?

An **embedding** is a numerical vector that represents an item---such as
a word, sentence, paragraph, image, or product---in a learned space.

An embedding model converts an input into a vector:

``` text
"lightweight running shoes"
             |
             v
       Embedding model
             |
             v
[0.12, -0.44, 0.91, ...]
```

The vector has many dimensions. Real embedding dimensions may be
hundreds or thousands, depending on the model.

The goal of a semantic embedding model is to place items with related
meanings near each other according to a similarity measure.

For example, these phrases may have similar embeddings:
- Lightweight
running shoes.
- Jogging footwear with low weight.
- Shoes for daily
running.

These may be less similar:
- Stainless steel cooking pot.
- Database
connection timeout.

The model learns useful geometry from training---not from a developer
manually assigning a meaning to every vector position.

## 11.3 Similarity

A common measure is **cosine similarity**:

\[ `\operatorname{cosine}`{=tex}(A,B) =
`\frac{A \cdot B}{\|A\|\|B\|}`{=tex} \]

It measures the angle between two vectors:
- Near 1: similar
direction.
- Near 0: approximately orthogonal.
- Near -1: opposite
direction.

This is one common measure, not a universal rule. Some systems use dot
product or Euclidean distance, and the right choice depends on how the
embedding model was trained and whether vectors are normalised.

## 11.4 Why embeddings matter

Keyword search often relies on matching words. Semantic search can match
meaning even when the exact words differ.

Search query:

``` text
"jogging shoes"
```

Product description:

``` text
"Lightweight Nike footwear designed for daily road running."
```

A keyword system may miss the match if the exact words do not overlap
enough. A semantic system can retrieve it because the query and
description are close in embedding space.

------------------------------------------------------------------------

# 12. Attention: Query, Key, Value and attention score

Attention is one of the most important ideas behind transformers.

## 12.1 Why is attention needed?

Consider:

``` text
The animal didn't cross the road because it was tired.
```

To interpret "it", a language model needs to use relevant context. In
another sentence, the relevant reference might be different.

Attention lets each token build a representation by considering other
tokens in the sequence, with learned relevance scores.

Attention is not a human-style spotlight. It is a mathematical operation
over vectors.

## 12.2 Query, Key and Value: an intuitive analogy

Imagine a library:
- **Query:** What information am I looking for? -
**Key:** What is each book/document about?
- **Value:** What information
does each book/document contain?

A query is compared with keys to calculate relevance. Those relevance
scores are used to combine the corresponding values.

In transformer attention:
- Query vectors represent what a position is
looking for.
- Key vectors represent what each position offers for
matching.
- Value vectors carry information that can be mixed into the
output.

Q, K and V are produced from the input representations using learned
linear transformations.

## 12.3 Small numerical example

Suppose a token's query is:

\[ Q = \[1, 0\] \]

Two other tokens have keys:

\[ K_1 = \[1, 0\], `\quad`{=tex}K_2 = \[0, 1\] \]

Use a simple dot product for an intuitive score:

\[ Q `\cdot`{=tex}K_1 = 1 \] \[ Q `\cdot`{=tex}K_2 = 0 \]

The first key matches the query more strongly.

Suppose their values are:

\[ V_1 = \[10, 0\], `\quad`{=tex}V_2 = \[0, 10\] \]

If the attention weights are approximately 0.73 and 0.27, the weighted
output is:

\[ 0.73V_1 + 0.27V_2 = \[7.3,;2.7\] \]

This is a simplified example. Real attention uses scaled dot products
and learned projections.

## 12.4 Scaled dot-product attention

The standard formula is:

\[ `\operatorname{Attention}`{=tex}(Q,K,V) =
`\operatorname{softmax}`{=tex}`\left`{=tex}(`\frac{QK^T}{\sqrt{d_k}}`{=tex}`\right`{=tex})V
\]

Step by step: 1. Multiply queries by transposed keys: (QK\^T). 2. Divide
by (`\sqrt{d_k}`{=tex}), where (d_k) is the key-vector dimension. 3.
Apply softmax to turn scores into weights. 4. Multiply the weights by
values. 5. Obtain a weighted combination of value vectors.

Why divide by (`\sqrt{d_k}`{=tex})? Dot products can become large as
vector dimension grows. Scaling helps keep values in a range where
softmax gradients are more manageable.

## 12.5 Self-attention

In **self-attention**, queries, keys and values are all derived from the
same sequence of token representations.

``` text
Tokens:   The     cat     sat     outside
            \      |      /         /
             \     |     /         /
              Self-attention
                    |
                    v
       Context-aware token representations
```

Each token can use information from other allowed tokens to build a
context-aware representation.

For a causal language model such as a GPT-style model, a **causal mask**
prevents a position from attending to future tokens. When predicting the
next token, the model must not see the answer it is supposed to predict.

## 12.6 Multi-head attention

Instead of using one attention calculation, a transformer commonly uses
multiple attention heads.

Each head has its own learned projections and can learn different
relationships. Their outputs are combined and projected.

``` text
Input representations
        |
        +--------+--------+--------+
        |        |        |        |
      Head 1   Head 2   Head 3   Head 4
        |        |        |        |
        +--------+--------+--------+
                 |
           Concatenate
                 |
          Output projection
                 |
          Combined result
```

Do not assume that one head always means "grammar" and another always
means "meaning". Attention heads can develop specialised patterns, but
interpreting them is a research problem.

------------------------------------------------------------------------

# 13. Transformer architecture and LLMs

## 13.1 Transformer versus LLM

These terms are related but not interchangeable.

-   **Transformer:** A neural-network architecture introduced for
    sequence processing. It uses attention and other building blocks.
-   **LLM:** A large language model trained to process or generate
    language.

Many modern LLMs use transformers, but:
- A transformer is not
automatically an LLM.
- A transformer can be used for vision, audio, or
other tasks.
- Not every language model must use a transformer
architecture.

## 13.2 Main parts of a decoder-only transformer

A GPT-style decoder-only transformer can be simplified as:

``` text
Input text
    |
    v
Tokenizer
    |
    v
Token IDs
    |
    v
Token embeddings + position information
    |
    v
+-----------------------------------+
| Transformer block                 |
|                                   |
|  Masked multi-head self-attention |
|               |                   |
|       Residual connection         |
|       + Normalisation             |
|               |                   |
|       Feed-forward network        |
|               |                   |
|       Residual connection         |
|       + Normalisation             |
+-----------------------------------+
              |
        Repeat N blocks
              |
              v
       Final normalisation
              |
              v
       Output projection
              |
              v
      Vocabulary logits
              |
              v
     Next-token selection
```

This is a conceptual diagram. Exact ordering and components vary between
architectures.

## 13.3 Token embeddings and position information

A token ID is an integer, but the transformer needs a vector
representation. An embedding table maps each token ID to a learned
vector.

The model also needs information about token order. Position information
may be supplied through positional embeddings, rotary position
embeddings (RoPE), or another method, depending on the architecture.

Without order information, the model would have difficulty
distinguishing:
- "Dog bites man."
- "Man bites dog."

## 13.4 Attention block

The attention block: 1. Takes the current token representations. 2.
Projects them into Q, K and V. 3. Calculates attention weights. 4.
Combines value vectors. 5. Projects the result back into the model's
hidden dimension.

The causal mask ensures that a position cannot use future tokens in an
autoregressive model.

## 13.5 Feed-forward network (MLP)

After attention, a position-wise feed-forward network transforms each
token representation. It commonly contains linear layers and a nonlinear
activation.

A useful mental model:
- Attention lets token positions exchange
information.
- The feed-forward network transforms the information at
each position.

## 13.6 Residual connections and normalisation

A **residual connection** adds a block's input to its output. It helps
information and gradients flow through deep networks.

**Normalisation** stabilises the scale of activations and can make
training more reliable.

These are important engineering components, not decorative extras.

------------------------------------------------------------------------

# 14. What happens internally when we send a query to an LLM?

Suppose a user enters:

``` text
Explain dependency injection with a C# example.
```

A simplified inference path:

``` text
User / application
       |
       v
API request reaches model service
       |
       v
Messages and instructions are assembled
       |
       v
Tokenizer converts text to token IDs
       |
       v
Model processes token IDs
       |
       v
Transformer layers calculate representations
       |
       v
Output layer produces next-token scores
       |
       v
Decoding chooses a token
       |
       v
Repeat token generation
       |
       v
Stop token / output limit / stop condition
       |
       v
Response returned to application
```

Additional practical details:
- A serving system may apply system
instructions and conversation history.
- It may use a prompt template or
structured message format.
- The model may stream generated tokens as
they are produced.
- Safety filters or output checks may run before or
after generation.
- The application may call tools and feed tool results
back to the model.
- The model's response may be formatted as plain
text, JSON, or another structured output.

The LLM is usually one component in a larger application---not the
entire application.

------------------------------------------------------------------------

# 15. Fine-tuning

## 15.1 What is fine-tuning?

**Fine-tuning means continuing the training of an already pretrained
model on a more specific dataset or objective.**

Imagine a general language model that can explain many topics. You want
it to follow your company's support-answer style.

You might fine-tune it using examples such as:

``` text
Input:
Customer asks how to reset a password.

Expected style:
1. Give safe reset steps.
2. Never ask for the customer's password.
3. Use the approved support tone.
```

The model's parameters are updated so that its behaviour becomes more
suitable for the target task or domain.

## 15.2 Pretraining versus fine-tuning

  ---------------------------------------------------------------------
  Pretraining                        Fine-tuning
  ---------------------------------- ----------------------------------
  Broad, large-scale training        Further training for a target need

  Learns general language patterns   Adapts behaviour, task, or domain
  and capabilities                   

  Usually computationally expensive  Often smaller, but can still be
                                     expensive

  Usually precedes task adaptation   Starts from an existing pretrained
                                     model
  ---------------------------------------------------------------------

## 15.3 Fine-tuning versus RAG

This is a crucial distinction.

  ---------------------------------------------------------------------
  Need                               Often consider
  ---------------------------------- ----------------------------------
  Teach a consistent output format   Fine-tuning or prompting
  or response style                  

  Add current product prices         RAG / live data tool

  Answer from internal policy        RAG
  documents                          

  Change model behaviour for a       Fine-tuning
  repeated task                      

  Retrieve a specific customer's     Database/API tool
  latest order                       

  Reduce repeated prompt examples    Fine-tuning may help, depending on
                                     the task
  ---------------------------------------------------------------------

Fine-tuning is not the same as uploading documents into a model. It
changes model parameters. RAG retrieves relevant information at request
time and supplies it as context.

------------------------------------------------------------------------

# 16. Retrieval-Augmented Generation (RAG)

## 16.1 What is RAG?

**RAG stands for Retrieval-Augmented Generation.** It combines
information retrieval with language generation.

Instead of asking an LLM to answer only from its learned parameters, the
application first retrieves relevant information from an external
knowledge source and includes it in the model's context.

``` text
User question
     |
     v
Retrieve relevant information
     |
     v
Build prompt with evidence
     |
     v
LLM generates answer
     |
     v
Answer grounded in retrieved context
```

The retrieval system might search:
- PDF documents.
- Word documents. -
Product catalogues.
- Knowledge-base articles.
- SQL data.
- Graph
databases.
- APIs and other systems.

RAG is an application architecture. It is not one special model.

## 16.2 Why is RAG needed?

An LLM's pretrained parameters have limitations:
- They may not contain
your private company documents.
- Their training knowledge may be out of
date.
- They may not know a customer's current order status.
- They can
generate plausible but unsupported statements.
- Updating model
parameters for every changing document is impractical.

RAG helps by retrieving relevant, current information when the question
is asked.

### Example: internal leave policy

Question:

``` text
How many annual leaves can an employee carry forward?
```

Without RAG, the model may guess based on general knowledge.

With RAG: 1. Search the approved HR policy. 2. Retrieve the relevant
paragraph. 3. Include that paragraph in the prompt. 4. Ask the LLM to
answer using the supplied evidence. 5. Return the answer with a source
reference.

RAG can reduce unsupported answers, but it does not guarantee
correctness. Retrieval can return the wrong passage, and the model can
misread good evidence. Evaluation, access control, and source citations
matter.

## 16.3 RAG ingestion pipeline

The ingestion pipeline prepares knowledge before users ask questions.

``` text
Documents / web pages / knowledge base
                  |
                  v
             Load data
                  |
                  v
         Extract text and metadata
                  |
                  v
              Clean text
                  |
                  v
              Chunk text
                  |
                  v
         Generate embeddings
                  |
                  v
      Store vectors + metadata
                  |
                  v
       Searchable knowledge index
```

Steps: 1. **Load:** Read PDF, DOCX, HTML, text, or another source. 2.
**Extract:** Convert content into text and preserve useful metadata. 3.
**Clean:** Remove noise such as repeated headers where appropriate. 4.
**Chunk:** Divide long content into smaller passages. 5. **Embed:**
Convert each chunk into a vector using an embedding model. 6. **Store:**
Save the vector, text, document ID, permissions, and metadata. 7.
**Index:** Make the records searchable.

## 16.4 RAG query pipeline

``` text
User question
     |
     v
Authenticate user
     |
     v
Understand / rewrite query (optional)
     |
     v
Create query embedding
     |
     v
Search relevant chunks
     |
     v
Apply permissions and filters
     |
     v
Rank and select best evidence
     |
     v
Build prompt with retrieved text
     |
     v
Call LLM
     |
     v
Generate answer + source references
```

A good implementation checks access permissions during retrieval. It
must not retrieve confidential material merely because a user knows how
to ask for it.

## 16.5 How do we retrieve data from documents?

Imagine a PDF policy:

``` text
Section 4: Annual Leave

Employees may carry forward up to 10 unused annual
leave days into the next calendar year, subject to
the conditions described in this policy.
```

During ingestion:
- Extract the text.
- Split it into a chunk. -
Generate an embedding for that chunk.
- Store the chunk text, embedding,
document name, page/section, and access metadata.

At query time:
- User asks: "How many annual leave days can I carry
forward?"
- Embed the question.
- Search for similar chunk vectors. -
Retrieve the section above.
- Send it to the LLM with the question. -
The LLM answers based on the section and cites the policy.

## 16.6 How do we retrieve data from SQL?

Not all RAG-like systems use vector search for every data source.

Suppose an e-commerce database has:

``` sql
Orders(OrderId, CustomerId, OrderDate, Status, Total)
OrderItems(OrderId, ProductId, Quantity, UnitPrice)
Products(ProductId, Name, Category, Price)
```

Question:

``` text
What is the status of order 10452?
```

This is structured, exact data. A SQL query or a controlled business API
is usually more appropriate than semantic vector search:

``` sql
SELECT OrderId, Status, OrderDate, Total
FROM Orders
WHERE OrderId = @OrderId;
```

The application can: 1. Identify the requested operation. 2. Validate
the user's identity and access. 3. Use a parameterised, allow-listed
query or business API. 4. Return the result to the LLM. 5. Ask the LLM
to explain the result.

**Never give an LLM unrestricted production database access.** Use
read-only permissions where possible, parameterised queries,
allow-lists, row-level authorisation, limits, auditing, and approval for
sensitive operations.

## 16.7 Documents, SQL and graph databases: when to use each

  -----------------------------------------------------------------------
  Source                  Best suited to          Example
  ----------------------- ----------------------- -----------------------
  Document store + vector Unstructured text and   HR policies, PDFs,
  index                   semantic retrieval      support articles

  SQL database            Structured records and  Order status, invoice
                          exact                   balance
                          filtering/aggregation   

  Graph database          Relationships between   Employee → team →
                          entities                project → service

  REST/API tool           Live operations in      Create or retrieve a
                          another system          support ticket

  Hybrid retrieval        Questions needing       Find a policy and check
                          multiple types of       an employee's current
                          evidence                balance
  -----------------------------------------------------------------------

A graph can represent relationships such as:

``` text
Employee: Asha
    |
    +---- belongs to ----> Team: Payments
                              |
                              +---- owns ----> Service: Invoice API
                                                  |
                                                  +---- depends on ----> SQL DB
```

A graph query is useful when the relationship path itself is important.
A vector search is useful when semantic similarity of text is important.
They can be combined.

## 16.8 Chunking

**Chunking** divides a large document into smaller pieces that can be
embedded and retrieved independently.

Why?
- Embedding an entire large document can make retrieval too
broad.
- The relevant paragraph may be buried inside unrelated
content.
- The LLM has a limited context budget.
- Smaller passages can
provide more focused evidence.

Example:

``` text
Original 30-page employee handbook
              |
              v
       Split into chunks
              |
      +-------+-------+
      |       |       |
      v       v       v
   Chunk 1 Chunk 2 Chunk 3 ...
   Leave   Benefits  Expenses
```

Common strategies:
- **Fixed-size chunking:** Split after a set number
of characters or tokens.
- **Overlapping chunking:** Let adjacent chunks
share some text so boundary information is not lost.
- **Structure-aware
chunking:** Split by headings, paragraphs, sections, or pages. -
**Semantic chunking:** Use content boundaries or semantic changes to
choose splits.

There is no universal perfect chunk size. Too small can lose context;
too large can reduce retrieval precision and consume more tokens. Test
with your documents and questions.

Metadata should often include:
- Document ID and title.
- Page number or
section heading.
- Effective date/version.
- Department or tenant. -
Access-control information.
- Source URL or file path.

## 16.9 Embeddings in RAG

The embedding model converts both:
- Each document chunk.
- The user's
search query.

into vectors in a compatible embedding space.

Then the retrieval engine compares the query vector with stored chunk
vectors.

``` text
Document chunk ----------------> Embedding model ---> Vector A
                                                           |
                                                           v
                                                     Vector index
                                                           ^
                                                           |
User query --------------------> Embedding model ---> Query vector
```

Use a compatible embedding model and configuration for stored documents
and queries. If you change embedding models, you may need to regenerate
the stored vectors.

## 16.10 Retrieval quality and reranking

A vector database may return the top 20 candidates. A separate
**reranker** can inspect the query and each candidate more deeply and
reorder them by relevance.

A common pattern: 1. Retrieve a wider candidate set cheaply. 2. Rerank
candidates. 3. Keep the best few. 4. Supply them to the LLM.

Other retrieval improvements include:
- Keyword + vector hybrid
search.
- Metadata filtering.
- Query rewriting.
- Multiple query
generation.
- Deduplication.
- Parent-child chunk retrieval.

------------------------------------------------------------------------

# 17. Vector databases

## 17.1 What is a vector database?

A **vector database** stores and searches vector embeddings, usually
with metadata and sometimes the original text or a reference to it.

Its key job is to efficiently find vectors that are similar to a query
vector.

A record might look conceptually like:

``` json
{
  "id": "product-1001",
  "vector": [0.12, -0.44, 0.91],
  "text": "Lightweight running shoes for road jogging",
  "metadata": {
    "brand": "Nike",
    "category": "Running footwear",
    "price": 4999
  }
}
```

The vector shown is shortened and illustrative.

## 17.2 Why do we need one?

Imagine a catalogue containing millions of product descriptions.
Comparing a query with every vector one by one can become expensive.

Vector databases and vector indexes use indexing techniques---often
approximate nearest-neighbour methods---to search large collections
efficiently.

The trade-off can include:
- Search speed.
- Recall (whether relevant
neighbours are found).
- Memory usage.
- Index build/update cost.

## 17.3 How is a vector database different from SQL?

  ----------------------------------------------------------------------
  Feature             Relational SQL database   Vector database
  ------------------- ------------------------- ------------------------
  Main data model     Tables, rows, columns     Vectors plus metadata

  Typical query       Exact filters, joins,     Nearest/similar vectors
                      aggregates                

  Example             `WHERE OrderId = 10452`   Find chunks closest to a
                                                query embedding

  Strength            Structured transactional  Semantic similarity
                      data                      retrieval

  Typical use         Orders, payments,         Document and product
                      customers                 similarity
  ----------------------------------------------------------------------

A vector database does not replace SQL. An application often uses both.

Many SQL databases now support vector types or vector indexes. The
important distinction is the query capability and workload, not merely
the product label.

## 17.4 Semantic search versus keyword search

**Keyword search:** Finds matching words or terms. It may use inverted
indexes, ranking such as BM25, and linguistic processing.

**Semantic search:** Uses embeddings to find content that is
conceptually related, even if the exact words differ.

Example:

Query: "jogging shoes"

Product text: "Nike lightweight footwear for daily road running"

A keyword system may find only limited overlap. A semantic embedding
model may represent both as related to running footwear, allowing vector
search to retrieve the product.

Semantic search can also make mistakes. It may retrieve conceptually
related but unsuitable items. Combine it with structured filters and
ranking.

## 17.5 E-commerce example: jogging shoes → Nike lightweight footwear

Suppose the catalogue has these products:

  -----------------------------------------------------------------------
  ID                      Product description     Metadata
  ----------------------- ----------------------- -----------------------
  P101                    Lightweight             Brand: Nike; category:
                          road-running footwear   Running

  P102                    Leather formal office   Brand: Clarks;
                          shoes                   category: Formal

  P103                    Trail running shoes     Brand: Adidas;
                          with deep grip          category: Trail

  P104                    Lightweight gym         Brand: Puma; category:
                          training shoes          Training
  -----------------------------------------------------------------------

### Ingestion flow

Each product's description (and possibly selected attributes) is sent to
an embedding model. The resulting vector is stored with product ID and
metadata.

``` text
Product catalogue
       |
       v
Description + useful attributes
       |
       v
Embedding model
       |
       v
Vector + product ID + metadata
       |
       v
Vector database / index
```

### Search flow

Customer asks:

``` text
"I need jogging shoes that are light for daily running."
```

1.  The application receives the query.
2.  It may add context such as selected category, size, price range, and
    user filters.
3.  The embedding model converts the query into a vector.
4.  The vector index finds nearby product vectors.
5.  Metadata filters remove products outside the requested price, size,
    stock, or category.
6.  A ranking stage orders the candidates.
7.  The application fetches authoritative product details and
    availability from the product service/SQL database.
8.  The LLM may explain the matches in natural language.

``` text
Customer: "light jogging shoes for daily running"
                    |
                    v
             Search API
                    |
                    v
            Query embedding
                    |
                    v
       Vector similarity retrieval
                    |
           Candidate product IDs
                    |
                    v
       Metadata filters / reranking
                    |
                    v
       Product service / SQL lookup
                    |
                    v
      Name, current price, size, stock
                    |
                    v
         Optional LLM explanation
                    |
                    v
 "Nike road-running shoe is a close match
  because it is lightweight and designed
  for daily running."
```

### What did the vector database do?

It did not decide that Nike is the best brand. It:
- Stored product
embeddings.
- Compared the query embedding with stored embeddings. -
Returned similar product records or IDs.
- Applied supported metadata
filtering.

The recommendation system, business rules, product service, and possibly
an LLM contribute to the final result.

### Where did the LLM come in?

A basic semantic search does not require an LLM. An embedding model plus
vector search can retrieve candidates.

An LLM can be used to:
- Understand a conversational query.
- Extract
preferences.
- Rewrite the query.
- Explain why a product matches.
- Ask
a clarifying question.

Do not let generated text invent current price or stock. Fetch those
from the authoritative product service.

## 17.6 Pinecone and Chroma

**Pinecone** and **Chroma** are tools used to store and retrieve vector
embeddings.

-   **Pinecone:** A managed vector database service designed for vector
    search workloads.
-   **Chroma:** An open-source vector database/tool commonly used in
    local development and application prototypes, with deployment
    options that depend on the chosen setup.

Conceptual Python example (API details may vary by version):

``` python
# Pseudocode: embed and store a document
document = "Lightweight running shoes for road jogging"
vector = embedding_model.embed(document)

collection.add(
    ids=["product-1001"],
    embeddings=[vector],
    documents=[document],
    metadatas=[{"brand": "Nike", "category": "Running"}]
)

# Later: search using a query embedding
query = "light jogging shoes"
query_vector = embedding_model.embed(query)

results = collection.query(
    query_embeddings=[query_vector],
    n_results=5
)
```

This illustrates the concept, not a guaranteed copy-paste API for every
version.

------------------------------------------------------------------------

# 18. Prompting: zero-shot, few-shot and many-shot

A **prompt** is the input and instructions supplied to a model.
Prompting helps shape the response without necessarily changing model
parameters.

## 18.1 Zero-shot prompting

Zero-shot means asking the model to perform a task without providing
task examples.

``` text
Classify this customer message as Positive, Neutral, or Negative.

Message:
"The delivery arrived two days late."

Return only the label.
```

The model uses capabilities learned during training and the instructions
in the prompt.

## 18.2 Few-shot prompting

Few-shot prompting provides a small number of examples so the model can
infer the expected pattern.

``` text
Classify the sentiment.

Example 1:
Message: "Excellent product and fast delivery."
Label: Positive

Example 2:
Message: "The product is okay."
Label: Neutral

Example 3:
Message: "The item arrived broken."
Label: Negative

Now classify:
Message: "The delivery arrived two days late."
Label:
```

Examples demonstrate the desired task, output format, and sometimes edge
cases.

## 18.3 Many-shot prompting

Many-shot prompting supplies a larger number of examples. It can help
with complex patterns or domain-specific formats, but consumes more
context tokens and may increase latency and cost.

More examples do not always mean better results. Poor or inconsistent
examples can confuse the model.

## 18.4 Few-shot prompting in a RAG pipeline

RAG and few-shot prompting solve different problems:
- RAG supplies
**knowledge/evidence** relevant to the current question.
- Few-shot
examples demonstrate **how to perform or format** the task.

A prompt may include both:

``` text
SYSTEM INSTRUCTION
Answer using only the supplied policy evidence.
If evidence is insufficient, say so.
Return a concise answer and cite the section.

FEW-SHOT EXAMPLE
Question: How many days can be carried forward?
Evidence: "Up to 10 days..."
Answer: Up to 10 days. [Annual Leave, Section 4]

CURRENT USER QUESTION
How many days can I carry forward?

RETRIEVED EVIDENCE
"Employees may carry forward up to 10 unused annual
leave days into the next calendar year..."
```

The example teaches the response pattern. The retrieved passage provides
the actual answer.

------------------------------------------------------------------------

# 19. MCP: Model Context Protocol

## 19.1 Why do we need MCP?

An LLM on its own does not automatically have access to GitHub, Zendesk,
Azure, or a company's internal systems.

Traditionally, every application might implement its own custom
integration for every tool. That creates repeated work: -
Authentication.
- API request handling.
- Tool descriptions.
- Input
validation.
- Error handling.
- Output formatting.

**Model Context Protocol (MCP)** is an open protocol for connecting AI
applications to external tools and context providers through a
consistent interface.

It is useful to think of MCP as a standardised way for an AI host/client
to discover and invoke capabilities exposed by MCP servers.

## 19.2 Main MCP participants

-   **MCP host:** The AI application that coordinates the experience.
-   **MCP client:** The component inside the host that communicates with
    an MCP server.
-   **MCP server:** A program exposing capabilities such as tools,
    resources, or prompts.

An MCP server is not necessarily a remote cloud service. It can run
locally or remotely, depending on the transport and deployment.

## 19.3 Example: GitHub MCP server

User asks:

``` text
Show me the open pull requests assigned to me.
```

Conceptual flow:

``` text
                 User
                   |
                   v
              AI Host
                   |
                   v
              MCP Client
                   |
                   v
                  LLM
                   |
        decides a GitHub tool is useful
                   |
                   v
          MCP Client sends tool call
                   |
                   v
          GitHub MCP Server
                   |
                   v
             GitHub API
                   |
                   v
     Pull request data returned
                   |
                   v
          MCP Client / Host
                   |
                   v
          LLM interprets data
                   |
                   v
          Response to user
```

A simplified interaction: 1. The host connects to an MCP server. 2. The
server advertises available tools, for example `list_pull_requests`. 3.
The host makes tool descriptions available to the model. 4. The model
decides a tool is needed and emits a structured tool call. 5. The
host/client invokes the tool through MCP. 6. The MCP server calls GitHub
using its configured credentials. 7. The result is returned to the host.
8. The model uses the result to formulate the answer.

The exact tool names and inputs depend on the server implementation.

## 19.4 Zendesk and Azure examples

A Zendesk MCP server might expose tools to:
- Search support tickets. -
Read a ticket.
- Add a comment.
- Create a ticket, if permitted.

An Azure-related MCP server might expose tools to:
- Inspect
resources.
- Query permitted monitoring information.
- Read deployment
status.
- Interact with selected Azure services.

A GitHub MCP server might expose tools to:
- Search repositories.
- Read
issues.
- List pull requests.
- Inspect files or commits.

**Security warning:** Tool access is real access. Use least-privilege
credentials, scoped permissions, confirmation for destructive actions,
audit logs, and careful handling of untrusted tool output. A model
should not be trusted to enforce security by itself.

## 19.5 Direct LLM request versus MCP-enabled request

Without tools:

``` text
User question ---> LLM ---> Text response
```

With tools:

``` text
User question
      |
      v
 AI host / MCP client
      |
      v
      LLM
      |
      +---- tool call ----> MCP server ----> GitHub / Zendesk / Azure
      |                         |
      |<------ tool result -----+
      |
      v
Final LLM response
```

The model does not magically connect to GitHub just because MCP exists.
The host, client, server, authentication, and permitted tools must all
be configured.

## 19.6 MCP versus RAG

  ---------------------------------------------------------------------
  RAG                                MCP
  ---------------------------------- ----------------------------------
  Retrieves relevant knowledge for a Standardises access to
  response                           tools/context providers

  Often retrieves document chunks    Can expose operations, resources,
                                     and prompts

  Often uses embeddings/vector       Uses a protocol for client-server
  search                             interaction

  Example: retrieve HR policy        Example: query a GitHub pull
  paragraph                          request

  Usually read-oriented, but         Tools can read or perform actions
  architectures vary                 
  ---------------------------------------------------------------------

They can work together. An MCP server could expose a search capability
that an AI application uses as part of a RAG-like workflow.

------------------------------------------------------------------------

# 20. Context engineering

## 20.1 What is context engineering?

Prompt engineering focuses on writing good instructions. **Context
engineering** is broader: it is the design of all information supplied
to a model at the moment it performs a task.

That context may include:
- System instructions.
- Developer
instructions.
- User request.
- Conversation history.
- User preferences
or permitted memory.
- Retrieved RAG passages.
- Tool descriptions. -
Tool results.
- Current application state.
- Output schemas and
constraints.

A good context is relevant, accurate, current, authorised, and not
unnecessarily large.

## 20.2 Example: support assistant

User asks:

``` text
Why has my order not arrived?
```

Useful context might include: 1. User identity and authorisation. 2.
Order ID selected by the user. 3. Current shipment status from the
order/shipping API. 4. Relevant delivery policy passage from RAG. 5.
Instructions to distinguish confirmed facts from estimates. 6. A
required response format.

The assistant should not receive every order in the company database or
every policy document. It should receive only the authorised, relevant
information needed for this task.

## 20.3 Context engineering versus prompt engineering

  ---------------------------------------------------------------------
  Prompt engineering                 Context engineering
  ---------------------------------- ----------------------------------
  Improves instructions and examples Designs the complete information
                                     environment

  "Answer in three bullets"          Which documents, history, tools
                                     and permissions should be
                                     included?

  One part of the solution           Broader application-level
                                     discipline
  ---------------------------------------------------------------------

Context quality can be more important than making the prompt longer.

------------------------------------------------------------------------

# 21. Multimodal models

A **multimodal model** can process or generate more than one kind of
data, such as:
- Text.
- Images.
- Audio.
- Video.
- Spatial or
motion-related data.

A text-only model receives text tokens. A multimodal system may use
image patches, audio tokens, video frames, or specialised encoders
alongside text.

## 21.1 Image example

User uploads a photo and asks:

``` text
What objects are on this table?
```

A simplified flow:

``` text
Image
  |
  v
Image preprocessing / visual encoder
  |
  v
Visual representations
  |
  +------------------+
                     |
Text question ------> Model
                     |
                     v
             Combined reasoning
                     |
                     v
              Text response
```

Some systems convert image content into patches or other internal
representations. The exact architecture varies.

## 21.2 Audio example

A voice assistant may:
- Receive audio.
- Recognise speech or process
audio directly.
- Interpret the request.
- Call a tool if needed. -
Generate a text or audio response.

## 21.3 Video example

Video can be represented using sampled frames and audio. The system may
combine information across time to answer questions about events.

**Important:** Multimodal does not mean every model supports every
modality, or that it processes all media in the same way.

------------------------------------------------------------------------

# 22. AI agents: why do we need them?

## 22.1 LLM versus agent

An LLM generates outputs from its input. An **AI agent** is a system
that uses a model as part of a loop to pursue a goal, often by selecting
tools, observing results, and deciding what to do next.

An agent may:
- Interpret a goal.
- Break it into steps.
- Select
tools.
- Call APIs.
- Observe tool results.
- Decide whether another
step is needed.
- Stop when the goal is complete or blocked.

An agent is not necessarily fully autonomous. Many production systems
deliberately require human approval.

## 22.2 Example: "Find my failed deployment and explain it"

A normal LLM without access to systems can only offer general advice.

An agent with authorised tools could: 1. Query Azure deployment history.
2. Identify the failed deployment. 3. Read the relevant pipeline logs.
4. Inspect the linked commit. 5. Search internal runbooks with RAG. 6.
Summarise the likely cause. 7. Suggest a safe next step. 8. Ask for
approval before rerunning or changing anything.

``` text
User goal
   |
   v
Agent / orchestrator
   |
   v
LLM chooses next step
   |
   +----> Azure tool: deployment status
   |                 |
   |<----------------+
   |
   +----> Log tool: fetch failure details
   |                 |
   |<----------------+
   |
   +----> RAG: retrieve runbook
   |                 |
   |<----------------+
   |
   v
LLM combines evidence
   |
   v
Answer or request human approval
```

## 22.3 Why not just use an LLM?

A single LLM response is often enough for:
- Explaining a concept. -
Rewriting text.
- Summarising supplied content.

An agent becomes useful when the task requires multiple steps, external
information, tool use, or actions.

However, agents introduce complexity:
- Tool failures.
- Incorrect
plans.
- Loops.
- Higher latency and cost.
- Security risks.
- Harder
debugging and testing.

Use a simple deterministic workflow when the steps are known. Use an
agent when decisions genuinely need to be made dynamically.

## 22.4 Agent versus workflow

A workflow is usually a predefined sequence:

``` text
Step 1 -> Step 2 -> Step 3 -> Done
```

An agent can choose the next step based on observations:

``` text
Observe -> Decide -> Act -> Observe -> Decide -> ...
```

Many reliable systems combine both: deterministic boundaries and an LLM
for selected decisions.

------------------------------------------------------------------------

# 23. Chain of thought and reasoning models

## 23.1 What is chain of thought?

**Chain of thought** refers to intermediate reasoning steps used to
solve a problem. Research has explored prompting models to produce
intermediate steps because some multi-step tasks become easier when
broken down.

Example problem:

``` text
A product costs ₹1,000.
It has a 10% discount.
What is the final price?
```

A concise explanation: 1. 10% of ₹1,000 = ₹100. 2. ₹1,000
- ₹100 = ₹900.

This is a user-facing explanation. It is not a guarantee that the
model's internal computation exactly follows the words it prints.

## 23.2 What is a reasoning model?

A reasoning-oriented model is designed or trained to spend more
computation on difficult problems, such as:
- Complex mathematics. -
Multi-step coding tasks.
- Planning.
- Logic.
- Hard analysis.

Some systems use additional inference-time computation, specialised
training, or other techniques to improve performance on difficult tasks.

A reasoning model is still a machine-learning model. It can still make
mistakes, and a longer answer is not necessarily a better answer.

## 23.3 Do not confuse visible explanation with internal reasoning

A model's final explanation can be useful for understanding and checking
an answer. But the generated explanation may be incomplete or may not
faithfully expose every internal computation.

For engineering systems, evaluate the final result, evidence, tool
calls, and tests. Do not rely on a request to "show all thoughts" as a
correctness guarantee.

------------------------------------------------------------------------

# 24. Small Language Models (SLMs)

## 24.1 What is an SLM?

A **Small Language Model** is a language model designed to be smaller or
more resource-efficient than large general-purpose models.

There is no universally accepted parameter-count boundary separating
SLMs from LLMs. A model with fewer than 10 billion parameters is often
described as small in some contexts, but the label depends on the model
family and use case.

## 24.2 What is a parameter?

A parameter is a learned numerical value inside a model. In a neural
network, weights and biases are parameters.

For a language model, parameters are distributed across:
- Token
embedding layers.
- Attention projections.
- Feed-forward layers. -
Output projections.
- Other architecture components.

A model described as having 7 billion parameters has approximately seven
billion learned numerical values. This does **not** mean it knows seven
billion facts.

## 24.3 Why do parameters matter?

Parameter count can influence:
- Model capacity.
- Memory required to
store weights.
- Compute required for inference and training.
- Latency
and throughput.
- Potential capability, depending on architecture, data,
training and other factors.

But bigger is not automatically better for every application. A smaller
model can be cheaper, faster, easier to host, and sufficient for a
narrow task.

## 24.4 SLM use cases

-   Classifying support tickets.
-   Extracting fields from invoices.
-   Routing user requests.
-   Summarising short internal messages.
-   Generating structured output for a narrow domain.
-   Running locally or in a constrained environment.
-   Processing data where a smaller deployment is preferred.

A practical architecture may route simple tasks to a small model and
difficult tasks to a larger model.

------------------------------------------------------------------------

# 25. Distillation

## 25.1 What is knowledge distillation?

**Knowledge distillation** trains a smaller student model to imitate
useful behaviour from a larger teacher model.

``` text
       Large teacher model
              |
              | produces targets,
              | scores or responses
              v
        Distillation data
              |
              v
        Small student model
              |
              v
     Lower-cost specialised model
```

The teacher may provide:
- Generated answers.
- Probability
distributions over tokens.
- Intermediate representations, in some
methods.
- Labels or explanations for examples.

The student is trained to reproduce the teacher's outputs or behaviour.

## 25.2 Why use distillation?

A large model may be expensive to run. A distilled model may:
- Use less
memory.
- Run faster.
- Cost less per request.
- Be easier to deploy on
local or edge hardware.

But distillation can lose capabilities. A smaller student does not
automatically retain everything the teacher can do.

## 25.3 Example

A large teacher model classifies thousands of support messages into 20
categories and produces structured examples. A smaller student is
trained on those examples and may become good at that specific
classification task.

The student may not be a good general-purpose assistant. It is
specialised for the task it learned.

------------------------------------------------------------------------

# 26. Quantization

## 26.1 What is quantization?

**Quantization reduces the numerical precision used to represent model
weights and sometimes activations.**

For example:
- FP32: 32-bit floating-point representation.
- FP16/BF16:
16-bit formats.
- INT8: 8-bit integer representation.
- 4-bit
quantization: approximately 4 bits per quantized weight, with
method-specific metadata and scaling.

Lower precision can reduce memory usage and sometimes improve inference
speed.

## 26.2 Why does it matter?

Suppose a model has 7 billion parameters.

Very rough weight-storage estimates, ignoring metadata and runtime
overhead:

  Weight format           Approximate raw weight storage
  --------------------- --------------------------------
  FP32 (4 bytes)                                   28 GB
  FP16/BF16 (2 bytes)                              14 GB
  INT8 (1 byte)                                     7 GB
  4-bit (0.5 byte)                                3.5 GB

Actual memory use is higher or different depending on quantization
format, scales, temporary activations, KV cache, runtime, and hardware.

## 26.3 Trade-off

Benefits:
- Smaller model files.
- Lower memory requirements. -
Potentially faster inference.
- Ability to run models on less expensive
hardware.

Costs:
- Some quality loss may occur.
- Certain tasks may be more
sensitive to quantization.
- Performance depends on hardware and
kernels.
- Not every 4-bit method behaves the same.

## 26.4 Quantization versus distillation

  ---------------------------------------------------------------------
  Quantization                       Distillation
  ---------------------------------- ----------------------------------
  Changes numerical                  Trains a student to imitate a
  representation/precision           teacher

  Often applies to an existing model Produces a new trained student
                                     model

  Main goal often memory and         Main goal often smaller, cheaper
  inference efficiency               behaviour approximation

  Can preserve much of the same      Student may use a
  architecture                       different/smaller architecture
  ---------------------------------------------------------------------

They can be combined: distil a smaller model and then quantize it.

------------------------------------------------------------------------

# 27. Putting it all together: a realistic AI application

Imagine building an internal engineering assistant for a software
company.

User asks:

``` text
Why did the invoice API deployment fail, and what should I do?
```

The application may use several of the concepts in this guide:

``` text
                         USER
                           |
                           v
                    AI application
                           |
                           v
                 Context engineering
          (identity, instructions, history)
                           |
                           v
                    LLM / Agent
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
       MCP tools          RAG             SQL/API
       GitHub/Azure     Runbooks       Deployment data
          |                |                |
          v                v                v
     PR / pipeline      Relevant         Status and
     / log details      documentation     metadata
          |                |                |
          +----------------+----------------+
                           |
                           v
                  LLM synthesises evidence
                           |
                           v
             Answer with sources and uncertainty
                           |
                           v
              Human approves any risky action
```

Potential components:
- **LLM:** Understands the request and writes the
explanation.
- **Embeddings:** Represent runbook and documentation
chunks.
- **Vector database:** Retrieves semantically relevant
documentation.
- **RAG:** Supplies runbook evidence to the model. -
**SQL/API:** Retrieves exact deployment records.
- **MCP:** Connects the
AI host to GitHub or Azure tools.
- **Agent/orchestrator:** Decides
which tools to call and in what order.
- **Context engineering:**
Supplies relevant, authorised context.
- **Evaluation:** Tests whether
answers and tool calls are correct.
- **Human approval:** Controls risky
operations.

This is why modern AI engineering is more than calling an LLM API. It
involves data pipelines, retrieval, permissions, orchestration,
evaluation, reliability, and software architecture.

------------------------------------------------------------------------

# 28. Important terms: quick reference

  ---------------------------------------------------------------------
  Term                               Meaning in one sentence
  ---------------------------------- ----------------------------------
  AI                                 The broad field of systems
                                     performing tasks associated with
                                     intelligence

  ML                                 Learning patterns from examples

  Deep Learning                      ML using neural networks with
                                     multiple layers

  Neural network                     Connected mathematical units that
                                     transform numerical inputs

  Parameter                          A learned numerical value, such as
                                     a weight or bias

  Weight                             A parameter controlling the
                                     contribution of an input

  Bias                               An adjustable offset in a neuron's
                                     calculation

  Forward propagation                Passing input through a network to
                                     calculate output

  Loss                               A numerical measure of prediction
                                     error

  Backpropagation                    Computing gradients of loss with
                                     respect to parameters

  Optimiser                          Uses gradients to update model
                                     parameters

  Epoch                              One pass through the training
                                     dataset

  Token                              A unit used by a model's tokenizer

  Token ID                           Integer identifier for a token

  Embedding                          A learned numerical vector
                                     representing an item

  Context window                     The token context a model can
                                     process for a request

  LLM                                A large language model

  GPT                                Generative Pre-trained Transformer

  Transformer                        A neural-network architecture
                                     built around attention and related
                                     blocks

  Attention                          A mechanism for combining
                                     information from relevant token
                                     positions

  Query                              Attention vector representing what
                                     a position seeks

  Key                                Attention vector used to match
                                     against queries

  Value                              Attention vector carrying
                                     information to be combined

  Fine-tuning                        Further training of a pretrained
                                     model

  Supervised learning                Learning from input examples
                                     paired with labels

  Unsupervised learning              Finding structure without supplied
                                     labels

  Self-supervised learning           Creating training targets from the
                                     data itself

  Reinforcement learning             Learning action strategies from
                                     rewards

  RLHF                               Using human preferences as
                                     feedback in model alignment

  RAG                                Retrieving external evidence and
                                     supplying it to a generator

  Chunking                           Splitting documents into
                                     retrievable passages

  Vector database                    A system for storing and searching
                                     embeddings

  Semantic search                    Searching by meaning-related
                                     similarity

  Zero-shot                          Asking for a task without examples

  Few-shot                           Supplying a small number of
                                     examples in the prompt

  Many-shot                          Supplying a larger number of
                                     examples

  MCP                                A protocol for connecting AI
                                     applications to external
                                     capabilities/context

  Context engineering                Designing the full information
                                     supplied to a model

  Multimodal model                   A model that handles multiple data
                                     modalities

  Agent                              A system that uses a model and
                                     tools in a goal-directed loop

  Reasoning model                    A model designed/trained to handle
                                     harder multi-step tasks

  SLM                                A relatively small,
                                     resource-efficient language model

  Distillation                       Training a student model to
                                     imitate a teacher

  Quantization                       Representing model values with
                                     lower numerical precision
  ---------------------------------------------------------------------

------------------------------------------------------------------------

# 29. Suggested learning order

Do not try to master every topic in one sitting. Build the mental model
in layers.

  ----------------------------------------------------------------------
  Stage                 Topics                Practical exercise
  --------------------- --------------------- --------------------------
  1\. Foundations       AI vs ML vs DL,       Train a simple classifier
                        training, labels,     
                        loss                  

  2\. Neural networks   Neurons, weights,     Run a tiny neural network
                        forward/backward      and inspect loss
                        propagation           

  3\. Language models   Tokens, embeddings,   Tokenize a prompt and
                        context, next-token   inspect token IDs
                        prediction            

  4\. Transformers      Attention, Q/K/V,     Visualise attention on a
                        transformer blocks    short sentence

  5\. Model adaptation  Fine-tuning, SLMs,    Compare a small model with
                        distillation,         a larger API model
                        quantization          

  6\. Retrieval         Chunking, embeddings, Build a Q&A system over a
                        vector DB, RAG        few PDFs

  7\. Tool integration  MCP, APIs, context    Connect a read-only GitHub
                        engineering           tool

  8\. Agents and        Agents, reasoning,    Build a
  evaluation            test sets,            deployment-investigation
                        reliability           assistant
  ----------------------------------------------------------------------

## Suggested first practical project

Build a small **document question-answering application**:

1.  Start with 3--5 public PDF documents.
2.  Extract their text.
3.  Split them into chunks.
4.  Generate embeddings.
5.  Store chunks in Chroma or another vector store.
6.  Accept a user's question.
7.  Embed the question and retrieve relevant chunks.
8.  Send the question and retrieved evidence to an LLM.
9.  Return an answer with document/page references.
10. Create a small evaluation set and test whether the answer is
    supported by the retrieved evidence.

Start with a read-only system. Add authentication, document-level
permissions, monitoring, and production safeguards before using private
company documents.

------------------------------------------------------------------------

# 30. Final mental model

Keep these distinctions clear:

``` text
TRAINING
Data -> learning algorithm -> parameters adjusted -> trained model

INFERENCE
Prompt -> token IDs -> model computation -> next-token generation

SEMANTIC RETRIEVAL
Text -> embedding -> vector search -> relevant records

RAG
Question -> retrieve evidence -> add evidence to context -> LLM answer

TOOL USE / MCP
Question -> model chooses tool -> MCP client/server -> external system
        -> tool result -> model response

AGENT
Goal -> observe -> decide -> act -> observe -> repeat -> finish
```

The most important idea:

**The model is only one part of an AI product.** A reliable AI
application combines a suitable model with good data, retrieval, tools,
permissions, context, evaluation, and ordinary software-engineering
discipline.
