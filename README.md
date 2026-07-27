# ADK Multi-Agent Systems

A multi-agent system built using the Google Agent Development Kit (ADK) that orchestrates multiple AI agents to collaborate on complex tasks.

## Overview

This project demonstrates how to build sophisticated multi-agent pipelines where specialized agents divide responsibilities, communicate through shared session state, and pass control between one another to complete multi-step workflows.

## Features

- **Parent & Sub-Agent Architecture** - Hierarchical agent trees where a root agent delegates tasks to specialized sub-agents based on user intent
- **Session State Management** - Agents read and write to a shared state dictionary to pass information across turns and between agents
- **Sequential Workflows** - Agents execute in a defined order where each agent builds on the previous one's output
- **Iterative Refinement Loops** - A loop of agents that repeatedly improves output until a quality threshold is met
- **Parallel Processing** - Multiple agents run concurrently on independent tasks to reduce overall execution time

## Agent Architecture

### Parent & Sub-Agent System
A `steering` root agent that routes users to either:
- `travel_brainstormer` - helps users decide on a travel destination
- `attractions_planner` - builds a list of attractions for a chosen destination

### Movie Pitch Multi-Agent Pipeline
A `film_concept_team` SequentialAgent that orchestrates:

1. **writers_room** (LoopAgent)
   - `researcher` - gathers historical information using Wikipedia
   - `screenwriter` - transforms research into a three-act plot outline
   - `critic` - reviews the outline and either requests improvements or exits the loop

2. **preproduction_team** (ParallelAgent)
   - `box_office_researcher` - analyzes box office potential based on similar films
   - `casting_agent` - suggests casting ideas based on actor history

3. **file_writer** - compiles all reports and writes the final pitch to disk

## Tech Stack

- Google Agent Development Kit (ADK)
- Vertex AI (Gemini)
- LangChain Wikipedia Tool
- Pydantic
- Python 3.12

## Setup

1. Install dependencies:
```bash
pip install google-adk -r requirements.txt

Create a .env file in your agent directory:

GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=global
MODEL=gemini-2.0-flash

Run the agent:

adk web
Key Concepts
Concept	Description
sub_agents	Defines child agents that a parent can delegate to
output_key	Saves an agent's full response to a named state field
ToolContext	Gives tools access to session state and conversation history
exit_loop	Built-in tool that terminates a LoopAgent's iteration
max_iterations	Caps the number of loop iterations as a safety limit
