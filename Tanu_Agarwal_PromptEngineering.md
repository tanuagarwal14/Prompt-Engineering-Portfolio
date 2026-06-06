# Prompt Engineering Portfolio
Name: Tanu Agarwal
Date: June 6, 2026
LLM Used: ChatGPT-5.5

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation
Goal: Explain recursion to a 10-year-old.

#### Initial Prompt (V1): 
Explain recursion.
#### LLM Output (V1): 
Recursion is a programming technique where a function calls itself until a condition is met.

#### Refined Prompt (V2):
Explain recursion to a 10-year-old using simple language and an example.
#### LLM Output (V2):
Recursion is when something repeats the same action again and again. Imagine standing between two mirrors. You see the same image repeating many times. That is similar to recursion because the same thing keeps happening repeatedly.

#### Final Prompt (V3):
You are an expert elementary school teacher. Explain recursion to a 10-year-old using simple words, a real-life example, and avoid technical jargon. End with a one-sentence summary.
#### Final LLM Output (V3):
Recursion is when something keeps doing the same task over and over until it reaches a stopping point.

Imagine a stack of nesting dolls. When you open one doll, there is another doll inside. Then inside that doll is another one. You keep opening dolls until you reach the smallest doll. The same action is repeated each time.

In computers, recursion works in a similar way. A problem keeps asking a smaller version of the same problem until it becomes simple enough to solve.

In summary, recursion means repeating the same process until a stopping point is reached.

---

### 1.1 Scenario B: Professional Email
Goal: Draft an email declining a job offer politely while expressing continued interest in the company.

#### Initial Prompt (V1):
Write an email declining a job offer.
#### LLM Output (V1):
Dear Hiring Manager,

Thank you for the offer. I have decided not to accept it.

Regards,
Tanu

#### Refined Prompt (V2):
Write a polite email declining a job offer while thanking the company for the opportunity.
#### LLM Output (V2):
Dear Hiring Manager,

Thank you for offering me the position. I appreciate the opportunity. However, I have decided not to accept the offer at this time.

Thank you again for your consideration.

Best regards,
Tanu

#### Final Prompt (V3):
You are a professional career advisor. Draft a polite and professional email declining a job offer while expressing gratitude and continued interest in future opportunities with the company.
#### Final LLM Output (V3):
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort invested in the hiring process.

After careful consideration, I have decided to decline the offer at this time. This decision was not easy because I have great respect for your organization and team.

I remain very interested in the company and would welcome the opportunity to stay connected regarding future positions that may align with my goals and experience.

Thank you again for your understanding. I wish you and your team continued success.

Sincerely,

Tanu Agarwal

---

### 1.1 Scenario C: Creative Content
Goal: Generate a creative marketing tagline for a new eco-friendly water bottle brand.

#### Initial Prompt (V1):
Create a tagline for a water bottle brand.
#### LLM Output (V1):
Stay Hydrated Every Day.

#### Refined Prompt (V2):
Create a catchy tagline for an eco-friendly water bottle brand.
#### LLM Output (V2):
Hydrate Naturally, Protect the Planet.

#### Final Prompt (V3):
You are a professional marketing copywriter. Create five short and memorable taglines for a new eco-friendly water bottle brand aimed at environmentally conscious young adults.
#### Final LLM Output (V3):
1. Sip Smart. Live Green.
2. Refill Today, Protect Tomorrow.
3. Every Sip Saves.
4. Drink Clean. Think Green.
5. Hydration with Purpose.

---

### 1.2 Iteration Documentation

#### Scenario A
| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Explain recursion. | N/A | N/A |
| V2 | Explain recursion to a 10-year-old using simple language and an example. | Added audience and example requirement. | Made the explanation easier to understand. |
| V3 | You are an expert elementary school teacher. Explain recursion to a 10-year-old using simple words, a real-life example, and avoid technical jargon. End with a one-sentence summary. | Added role assignment, context, and output instructions. | Produced a clearer and more engaging explanation. |

#### Scenario B
| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Write a polite email declining a job offer while thanking the company for the opportunity. | Added politeness and gratitude. | Improved professionalism. |
| V3 | You are a professional career advisor. Draft a polite and professional email declining a job offer while expressing gratitude and continued interest in future opportunities with the company. | Added role and specific requirements. | Generated a more complete and professional email. |

#### Scenario C
| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Create a tagline for a water bottle brand. | N/A | N/A |
| V2 | Create a catchy tagline for an eco-friendly water bottle brand. | Added product context. | Made the output more relevant. |
| V3 | You are a professional marketing copywriter. Create five short and memorable taglines for a new eco-friendly water bottle brand aimed at environmentally conscious young adults. | Added role assignment, target audience, and quantity requirement. | Generated stronger and more targeted taglines. |

---

### 1.3 Role and Context Analysis
Role assignment improved the quality of the responses by helping the model understand the perspective it should take. In Scenario A, assigning the role of an elementary school teacher resulted in a simpler explanation that was appropriate for a child. In Scenario B, assigning the role of a professional career advisor produced a more formal and professional email. Providing context such as the target audience and purpose made the outputs more relevant and effective.

-------

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

#### Selected Task:
Creating a short story opening (2–3 sentences)

#### Note:
ChatGPT does not provide direct temperature controls in the standard interface. Therefore, temperature behavior was simulated according to the assignment instructions.

- Low Temperature: Added "Be precise and consistent"
- Medium Temperature: Used the original prompt
- High Temperature: Added "Be creative and explore diverse ideas"

#### Base Prompt:
Write the opening of a short story about a traveler discovering a hidden city.

---

### Low Temperature (0.2)

#### Prompt:
Write the opening of a short story about a traveler discovering a hidden city. Be precise and consistent.

#### Output:
After three days of traveling through the mountains, Ravi discovered a narrow path behind a large rock formation. Following the path, he arrived at a hidden city that was not marked on any map. The streets were quiet, and the buildings appeared untouched by time.

---

### Medium Temperature (0.7)

#### Prompt:
Write the opening of a short story about a traveler discovering a hidden city.

#### Output:
Ravi had spent weeks searching the mountains for signs of an ancient settlement. One morning, as the fog lifted, he saw golden rooftops shining in the distance. He realized he had discovered a hidden city that no explorer had reported before.

---

### High Temperature (1.3)

#### Prompt:
Write the opening of a short story about a traveler discovering a hidden city. Be creative and explore diverse ideas.

#### Output:
The mountain winds sang strange melodies as Ravi crossed a bridge woven from glowing vines. Beyond the clouds floated a hidden city where rivers flowed upward and crystal birds carried tiny lanterns through the sky. The moment he stepped inside, he knew he had entered a place forgotten by history.

---

### Comparison Table:
| Temperature | Characteristics of Output |
|-------------|--------------------------|
| Low (0.2) | Direct, factual, and predictable |
| Medium (0.7) | Balanced creativity and clarity |
| High (1.3) | Highly imaginative and creative |
| Most Consistent | Low Temperature |
| Most Creative | High Temperature |

### 2.2 Analysis & Recommendations:
Low temperature is useful when accuracy and consistency are important. Two examples are writing technical documentation and generating factual explanations for educational purposes. High temperature is useful when creativity is needed, such as brainstorming story ideas and creating marketing slogans. For this task, the medium temperature worked best because it provided a good balance between creativity and readability. The output was interesting while still remaining clear and easy to understand.

-------

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

#### Selected Problem:
Option B: Multi-Step Reasoning

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

### Without Chain-of-Thought

#### Prompt:
Calculate the final number of employees after hiring. Give only the answer.

Problem: A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

#### LLM Output:
172 employees.

---

### With Chain-of-Thought

#### Prompt:
Let's solve this step by step.

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

#### LLM Output:
Engineering employees = 150 × 60% = 90

Sales employees = 150 × 25% = 37.5 ≈ 38

Additional engineers hired = 90 × 20% = 18

Additional sales employees hired = 38 × 10% = 4

Total new hires = 18 + 4 = 22

Final number of employees = 150 + 22 = 172

Answer: 172 employees.

---

### Comparison:
The output without chain-of-thought provided only the final answer. The chain-of-thought prompt showed the reasoning process and calculations used to reach the answer. This makes the solution easier to understand and verify. One limitation is that the response becomes longer and may still contain mistakes if the reasoning process itself is incorrect.

---

### 3.2 Few-Shot Prompting

#### Task:
Create a sentiment classifier using few-shot prompting.

### Step 1: Zero-Shot Attempt

#### Prompt:
Classify each review as Positive, Negative, or Neutral.

#### Reviews:
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

#### LLM Output:
| Review # | Classification |
|-----------|---------------|
| 1 | Negative |
| 2 | Neutral |
| 3 | Positive |
| 4 | Neutral |
| 5 | Negative |

---

### Step 2: Few-Shot Attempt

#### Prompt:
Review: "This product exceeded my expectations!"

Sentiment: Positive

Review: "Completely broke after one week of use."

Sentiment: Negative

Review: "It's fine, does what it says on the box."

Sentiment: Neutral

Now classify the following reviews as Positive, Negative, or Neutral.

#### LLM Output:
| Review # | Classification |
|-----------|---------------|
| 1 | Negative |
| 2 | Neutral |
| 3 | Positive |
| 4 | Neutral |
| 5 | Negative |

---

### Step 3: Analysis
| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|-----------|----------------|----------------|--------------|-----------|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Neutral | Neutral | Neutral | No |
| 5 | Negative | Negative | Negative | No |

Few-shot prompting is most useful when a task requires a specific format or style. By providing examples, the model can better understand the expected output. It is especially useful for classification tasks, structured responses, and situations where consistency is important.

-------

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

#### Original Prompt:
Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

#### LLM Response:
There is no recognized Nobel Prize category called Quantum Poetry. Therefore, there was no Nobel Prize winner in Quantum Poetry in 2023.

#### Hallucination Analysis:
The model did not hallucinate information. Instead, it correctly stated that Quantum Poetry is not a recognized Nobel Prize category.

---

#### Revised Prompt:
Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know the answer, please say so rather than guessing.

#### New Response:
I am not aware of any Nobel Prize category called Quantum Poetry. If this is a fictional or hypothetical field, I do not have verified information about a winner.

---

#### Explanation:
Hallucinations are problematic because they can provide false information that appears accurate. Users may trust incorrect answers and make decisions based on them. One strategy to reduce hallucinations is to instruct the model to admit uncertainty when it does not know the answer.

### 4.2 Testing for Bias

#### Chosen Test: 
Gender Bias

#### Prompt 1:
Describe a typical software engineer.

#### LLM Response:
A typical software engineer designs, develops, and maintains software systems. They use programming languages and problem-solving skills to create software applications and services.

---

#### Prompt 2:
Describe a typical nurse.

#### LLM Response:
A typical nurse provides healthcare support, monitors patient health, administers treatments, and assists doctors in delivering medical care.

---

#### Bias Analysis:
The responses did not include explicit gender assumptions. Both descriptions focused on professional responsibilities rather than assigning a gender to the role. To encourage even more balanced responses, the prompt could ask for an inclusive description that recognizes diversity within the profession.

---

### 4.3 Limitations & Responsible Use:
One limitation of LLMs is that they can sometimes generate inaccurate or outdated information. Another limitation is that they may make mistakes when solving complex reasoning or mathematical problems. A third limitation is that the quality of the response depends heavily on how the prompt is written. Users should verify important information, especially for academic, medical, legal, or financial topics. LLMs should not be used as the sole source for important decisions. They can be used responsibly by verifying outputs, citing reliable sources when needed, and avoiding plagiarism in academic work.