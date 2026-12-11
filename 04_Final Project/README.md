# Boxy – An AI Agent-Powered Robotic Dog

## ITAI 2374 Final Project | Fall 2026

**Institution:** Houston Community College  
**Project Team:** Oman, Rauf, Raymond, and Trilok Kalani

## Project Overview

Boxy is an intelligent robotic dog developed using the SunFounder PiDog platform. The project integrates artificial intelligence, natural language processing, computer vision, sensor-driven behavior, and physical robotic control into an interactive autonomous system.

Unlike traditional scripted robotic demonstrations, Boxy uses an AI agent capable of interpreting user requests, selecting appropriate tools, executing actions, evaluating results, and determining subsequent actions.

## Project Objectives

- Integrate a large language model with physical robotic hardware.
- Enable natural language interaction through voice commands.
- Implement an agent-based decision-making architecture.
- Incorporate safety controls between AI-generated instructions and physical movement.
- Provide real-time monitoring and interactive control through a web dashboard.

## System Architecture

```text
Voice Command
      ↓
Whisper Speech Recognition
      ↓
GPT-4o-mini AI Agent
      ↓
Tool Selection and Execution
      ↓
Safety and Validation Layer
      ↓
PiDog Hardware and Sensors
      ↓
Feedback to AI Agent
      ↓
Piper Spoken Response
```

## Key Features

- Voice activation using the wake phrase "Hey Boxy"
- AI-powered decision-making and tool selection
- 27 available agent tools
- Camera-based environmental interpretation
- Face and color detection
- Ultrasonic obstacle detection
- Battery monitoring
- Interactive movement control
- Live web dashboard
- Emergency stop functionality
- Memory, reminders, and guard mode
- Simulated robot environment for software testing

## Technologies Used

| Technology | Application |
|---|---|
| Raspberry Pi | Embedded computing |
| SunFounder PiDog | Physical robotic platform |
| Python | Application development |
| GPT-4o-mini | Agent reasoning and tool selection |
| Whisper | Speech recognition |
| Piper | Text-to-speech |
| Vilib | Camera and computer vision |
| Pytest | Automated software testing |
| Ruff | Code quality and linting |
| Robot HAT | Sensor and actuator integration |

## Project Results

The following results were reported in the team's final presentation:

| Metric | Reported Result |
|---|---:|
| Automated tests passing | 64 |
| Available agent tools | 27 |
| Average response time | 2.6 seconds |
| Tool-call success during reported demonstration | 100% |
| Maximum agent steps per request | 12 |

## Safety and Reliability

Boxy incorporates multiple software-level safety mechanisms, including movement limits, action validation, obstacle detection, battery monitoring, emergency stop controls, and sensor failure handling.

These mechanisms help prevent unrestricted AI-generated instructions from directly controlling physical actuators.

## Source Code

The complete collaborative project repository, including source code, documentation, setup instructions, and automated tests, is available below:

**[Boxy – ITAI 2374 Group Project](https://github.com/Tikskalani/Boxy-ITAI2374-Group-Project)**

## Future Development

- Offline language model integration
- Environmental mapping and localization
- Autonomous navigation to named destinations
- Expanded sensor integration
- Continued improvement of robotic autonomy and reliability

## Learning Outcomes

This project brought together the major concepts explored throughout the semester, including robotic hardware, motion control, perception, sensor integration, artificial intelligence, software development, and system safety.

Boxy demonstrates how an AI agent can extend a traditional robotic platform beyond predefined actions into an interactive system capable of interpreting requests and responding through physical and digital tools.

## Acknowledgments

Developed collaboratively by Oman, Rauf, Raymond, and Trilok Kalani as the final project for ITAI 2374 at Houston Community College.

The project builds upon SunFounder's PiDog libraries and demonstration programs. Claude was used as a coding assistant, as disclosed in the team's final presentation.

---

[Return to Main Portfolio](../README.md)
