after you run the set up 

you need to change directory:
cd ~/cpu_rag
change environment: 
source venv/bin/activate    # ← THIS IS CRITICAL
run the python file to train the model on the data in the knowledge base 'kb':
python3 rag_cli.py


syntax to use the agent: ollama (agent name) "prompt to give agent"
