LangChain and Structured Data Processing Examples

This repository contains Python scripts demonstrating structured data processing and LangChain’s chaining & output parsing capabilities. The scripts use Pydantic, TypedDict, JSON schemas, and various LangChain components with OpenAI, HuggingFace, and Anthropic models to process text inputs (e.g., product reviews, black hole facts, cricket facts, unemployment reports) and generate structured or formatted outputs.

📂 Project Structure
Structured Data Processing

pydantic_demo.py – Defines a Pydantic Student model with fields like name, age, email, CGPA. Demonstrates conversion to dictionary and JSON.

typeddict_demo.py – Uses TypedDict to define a Person schema with name and age fields.

json_schema.json – JSON schema for a student object with properties like name and age.

with_structured_output_pydantic.py – Uses LangChain + Pydantic Review model to extract structured data from a Samsung Galaxy S24 Ultra review using OpenAI.

with_structured_output_typeddict.py – Same as above but uses TypedDict.

with_structured_output_json.py – Uses JSON schema with LangChain + OpenAI for review processing.

with_structured_output_llama.py – Uses HuggingFace TinyLlama + Pydantic Review model to process the same review.

students_dataset.csv – Empty CSV for storing student data.

Output Parsing

jsonoutputparser.py – JsonOutputParser generates 5 facts about a topic using HuggingFace (Gemma-2-2B).

pydanticoutputparser.py – PydanticOutputParser generates structured data (name, age, city) for a fictional person.

stroutputparser.py – Chains two prompts using HuggingFace: detailed report + 5-line summary.

stroutputparser1.py – Similar to above but uses OpenAI.

structuredoutputparser.py – StructuredOutputParser generates 3 facts about a topic using HuggingFace with a custom schema.

LangChain Chaining Examples

simple_chain.py – Generates 5 facts about a topic (e.g., cricket) using OpenAI.

sequential_chain.py – Chains two prompts: detailed report + 5-point summary (e.g., unemployment in India) using OpenAI.

parallel_chain.py – Uses RunnableParallel to generate notes + quiz about SVMs using OpenAI + Anthropic, then merges them.

conditional_chain.py – Conditional chain to classify feedback sentiment and generate an appropriate response using OpenAI.

⚙️ Prerequisites

Python 3.8+

Install required packages:

pip install pydantic langchain langchain-openai langchain-huggingface langchain-anthropic langchain-core python-dotenv


API Keys (set in .env file):

HuggingFace (for with_structured_output_llama.py, jsonoutputparser.py, pydanticoutputparser.py, stroutputparser.py, structuredoutputparser.py):

HUGGINGFACEHUB_API_TOKEN=your_huggingface_api_token


OpenAI (for pydantic_demo.py, with_structured_output_pydantic.py, with_structured_output_typeddict.py, with_structured_output_json.py, stroutputparser1.py, simple_chain.py, sequential_chain.py, parallel_chain.py, conditional_chain.py):

OPENAI_API_KEY=your_openai_api_key


Anthropic (for parallel_chain.py):

ANTHROPIC_API_KEY=your_anthropic_api_key

🚀 Usage
Structured Data Processing

Pydantic Demo

python pydantic_demo.py


Output: Prints the student's age from the dictionary representation.

TypedDict Demo

python typeddict_demo.py


Output: {'name': 'nitish', 'age': '35'}

Structured Output (Review Processing)

python with_structured_output_pydantic.py


Output: Structured review data, e.g.:

{
  "key_themes": ["performance", "camera", "battery", "S-Pen", "usability", "software", "price"],
  "summary": "The Samsung Galaxy S24 Ultra is a powerful device...",
  "sentiment": "pos",
  "pros": ["Insanely powerful processor", "Stunning 200MP camera", "Long battery life", "S-Pen support"],
  "cons": ["Heavy and large size", "Bloatware in One UI", "High price"],
  "name": "Nitish Singh"
}


JSON Schema Reference – json_schema.json
Students Dataset – students_dataset.csv (currently empty, can be populated)

Output Parsing

JSON Output Parser

python jsonoutputparser.py


Pydantic Output Parser

python pydanticoutputparser.py


String Output Parser (HuggingFace)

python stroutputparser.py


String Output Parser (OpenAI)

python stroutputparser1.py


Structured Output Parser

python structuredoutputparser.py

LangChain Chaining Examples

Simple Chain

python simple_chain.py


Sequential Chain

python sequential_chain.py


Parallel Chain

python parallel_chain.py


Conditional Chain

python conditional_chain.py

📝 Notes

Ensure .env has the correct API keys.

HuggingFace models (e.g., Gemma-2-2B, TinyLlama) may vary in performance vs OpenAI or Anthropic.

students_dataset.csv is empty by default; can be populated with real data.

chain.get_graph().print_ascii() in chaining scripts prints pipeline structure.

🔮 Future Improvements

Populate students_dataset.csv with sample data and scripts to process it.

Add error handling for API failures or invalid inputs.

Extend schemas in json_schema.json, structuredoutputparser.py, and pydanticoutputparser.py for complex data.

Add more chaining examples with different models/topics.

Include automated tests for parser outputs and chain behavior.
