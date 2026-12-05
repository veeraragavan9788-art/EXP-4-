# **EXP 4 – ADVANCED PROMPT ENGINEERING TECHNIQUES**
# Date: 05-12-2026
# Reg Number: 212225040132
## **1. AIM**

To implement and understand advanced prompt engineering techniques such as Zero-Shot Prompting, Few-Shot Prompting, Chain-of-Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting using engineering case studies.

## **2. OBJECTIVE**

1. To understand seven advanced prompt engineering techniques.
2. To design effective prompts for engineering applications.
3. To apply prompting techniques to real-world engineering problems.
4. To compare the generated AI outputs.
5. To evaluate the outputs based on reasoning, correctness, and token usage.

## **3. INTRODUCTION**

Prompt engineering is the process of designing instructions to guide AI models to generate accurate and useful responses.

Advanced prompt engineering techniques help AI solve complex problems by providing examples, assigning roles, organizing information, and asking relevant questions.

In this experiment, three engineering case studies are used:

1. Smart Irrigation System
2. Drone Navigation System
3. Robot Path Planning

The seven prompting techniques are implemented and evaluated using these applications.

## **4. ENGINEERING CASE STUDIES**

### **4.1 Smart Irrigation System**

<img width="730" height="560" alt="image" src="https://github.com/user-attachments/assets/23bd1c47-7808-426d-9fca-69abc902a366" />


A smart irrigation system uses sensors to monitor soil moisture and automatically control water supply to crops.

**Main components:**

- Soil moisture sensor
- Temperature sensor
- Microcontroller
- Water pump
- IoT monitoring system

**Purpose:** To reduce water wastage and provide the correct amount of water to crops.

### **4.2 Drone Navigation System**

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/d48cb178-195d-4f87-8c65-54b52cba9473" />


A drone navigation system helps an unmanned aerial vehicle move from one location to another using navigation technologies and sensors.

**Main components:**

- GPS module
- Camera
- Obstacle detection sensors
- Flight controller
- Battery

**Purpose:** To support safe navigation, obstacle awareness, and route planning.

### **4.3 Robot Path Planning**

<img width="608" height="342" alt="image" src="https://github.com/user-attachments/assets/b8313fde-ea04-4ccd-bc29-7a65ccc13806" />


Robot path planning is the process of finding a suitable route for a robot to move from a starting point to a destination while avoiding obstacles.

**Main components:**

- Robot
- Sensors
- Controller
- Environment map
- Path planning algorithm

**Purpose:** To help robots move efficiently and avoid obstacles.

## **5. IMPLEMENTATION OF ADVANCED PROMPT ENGINEERING TECHNIQUES**

### **5.1 ZERO-SHOT PROMPTING**

**Definition:**

Zero-Shot Prompting means asking AI to perform a task without providing any examples.

**Case Study:** Smart Irrigation System

**Prompt Used:**

```
Explain how a smart irrigation system works.
Describe the role of soil moisture sensors,
water pumps, and microcontrollers.
Explain how it helps farmers save water.
Use simple English.
```

**Sample AI Output:**

A smart irrigation system automatically supplies water to crops based on soil moisture levels. Soil moisture sensors measure the water content in the soil. The microcontroller receives the sensor data and decides whether watering is required. If the soil is dry, the water pump is activated. When sufficient moisture is reached, the pump is stopped. This system helps farmers save water, reduce manual work, and improve crop management.

**Observation:**

The AI generates a direct and understandable answer without requiring examples.

### **5.2 FEW-SHOT PROMPTING**

**Definition:**

Few-Shot Prompting means providing a few examples before asking AI to perform a task. It helps AI understand the expected answer format.

**Case Study:** Smart Irrigation System

**Prompt Used:**

```
Example 1:
Input: Soil is dry.
Output: The irrigation system should supply water.

Example 2:
Input: Soil has sufficient moisture.
Output: The irrigation system should stop watering.

Now answer:
Input: Soil moisture is low and the temperature is high.
Output: Explain what the smart irrigation system should do.
Use simple English.
```

**Sample AI Output:**

When soil moisture is low and temperature is high, the smart irrigation system identifies that crops may need water. The controller checks the sensor readings and activates irrigation when the configured conditions are satisfied. It monitors the moisture level and stops watering when the required level is reached.

**Observation:**

The AI follows the examples and produces an answer in the expected format.

### **5.3 CHAIN-OF-THOUGHT PROMPTING**

**Definition:**

Chain-of-Thought Prompting encourages AI to organize a problem into logical steps before generating the final answer.

**Case Study:** Robot Path Planning

**Prompt Used:**

```
You are solving a robot path planning problem.

Explain how a robot can find a suitable path
from a starting point to a destination.

Consider these stages:
1. Identify the starting point.
2. Identify the destination.
3. Identify obstacles.
4. Select a suitable path planning algorithm.
5. Find a safe and efficient route.

Present the final explanation in simple English.
```

**Sample AI Output:**

Robot path planning helps a robot move from one location to another.

1. Start Point: Identify the robot's current position.
2. Goal Point: Identify the destination.
3. Obstacle Detection: Identify objects that block the route.
4. Path Selection: Use an algorithm such as A\* to find a suitable route.
5. Movement: The robot follows the selected route while monitoring its surroundings.

The A\* algorithm uses distance information and estimated remaining cost to select a suitable path.

**Observation:**

The AI organizes the problem into logical steps and provides a structured explanation.

### **5.4 PERSONA PATTERN**

**Definition:**

Persona Pattern means assigning a specific role or identity to AI so that it responds from that professional perspective.

**Case Study:** Drone Navigation System

**Prompt Used:**

```
Act as an experienced robotics and drone engineering teacher.

Explain how a drone navigation system works.
Describe the functions of GPS, cameras,
sensors, and the flight controller.

Explain the importance of obstacle awareness
and safe navigation.

Use simple English suitable for engineering students.
```

**Sample AI Output:**

As a drone engineering teacher, I would explain that a drone navigation system helps a drone understand its position and surroundings.

- GPS helps identify the drone's location.
- Cameras help capture visual information.
- Sensors help detect nearby obstacles.
- The flight controller manages the drone's movement.

These components work together to support navigation and obstacle awareness. A properly designed navigation system helps improve safety and flight performance.

**Observation:**

The AI provides an educational explanation based on the assigned professional role.

### **5.5 REVERSE PROMPTING**

**Definition:**

Reverse Prompting means asking AI to create a suitable prompt based on a given problem, requirement, or desired output.

**Case Study:** Smart Irrigation System

**Prompt Used:**

```
I want to develop a smart irrigation system
for farmers using IoT technology.

Generate a detailed AI prompt that asks for:
1. Required hardware components.
2. Sensor functions.
3. System architecture.
4. Working process.
5. Advantages and limitations.

Make the generated prompt suitable for an engineering project.
```

**Sample AI Output:**

The AI generates the following prompt:

```
Design an IoT-based smart irrigation system
for agricultural fields.

Explain the required hardware components,
including soil moisture sensors, temperature sensors,
microcontrollers, water pumps, and communication modules.

Describe the system architecture, sensor monitoring,
automatic water control, advantages, and limitations.

Present the explanation using simple English
and a clear block diagram.
```

**Observation:**

The AI creates a new prompt from the given project requirement. This technique is useful when users are unsure how to write effective prompts.

### **5.6 GRAPH PROMPTING**

**Definition:**

Graph Prompting means asking AI to represent information using nodes and connections or a flowchart. It helps explain relationships between different components of a system.

**Case Study:** Smart Irrigation System

**Prompt Used:**

```
Create a flowchart showing the working
of a smart irrigation system.

Include:
1. Soil moisture sensor.
2. Microcontroller.
3. Moisture level checking.
4. Water pump.
5. Irrigation process.

Show the connection between each component
using arrows.
```

**Sample AI Output:**
<img width="1352" height="898" alt="image" src="https://github.com/user-attachments/assets/db76c563-a1ef-4570-b160-a869b5bb7ce5" />


**Flowchart Explanation:**

1. Soil moisture sensor measures soil moisture.
2. Sensor sends information to the microcontroller.
3. The controller checks the moisture level.
4. If the soil is dry, the water pump is activated.
5. If sufficient moisture is available, the pump remains off.

**Observation:**

The AI presents the system in a visual and understandable format. Graph Prompting is useful for understanding system architecture and component relationships.

### **5.7 ACTIVE PROMPTING**

**Definition:**

Active Prompting means allowing AI to ask relevant questions or request missing information before generating the final answer.

**Case Study:** Smart Irrigation System

**Prompt Used:**

```
You are an AI assistant helping to design
a smart irrigation system.

Before suggesting a solution, ask questions about:
1. Type of crop.
2. Soil moisture condition.
3. Size of agricultural land.
4. Water availability.
5. Type of irrigation method.

After receiving the answers, suggest a suitable
smart irrigation system in simple English.
```

**Sample AI Output:**

**AI Assistant:**

Before suggesting a smart irrigation system, I need some information.

1. Which crop are you growing?
2. What type of soil do you have?
3. How large is your agricultural land?
4. Is water available regularly?
5. Are you using drip irrigation or sprinkler irrigation?

**Example Customer Answers:**

- Crop: Tomato
- Soil: Sandy loam
- Land: 1 acre
- Water: Limited availability
- Irrigation: Drip irrigation

**Final AI Output:**

For this agricultural field, an IoT-based drip irrigation system can be considered.

It can use soil moisture sensors to monitor soil conditions and a microcontroller to control the water pump. Drip irrigation supplies water near the plant roots and can reduce water wastage. The system should be adjusted according to crop requirements and local agricultural guidance.

**Observation:**

The AI collects important information before providing a solution. This technique helps generate more relevant and personalized answers.

## **6. COMPARISON OF SEVEN PROMPTING TECHNIQUES**

| Prompting Technique | Main Purpose                        | Engineering Application |
| ------------------- | ----------------------------------- | ----------------------- |
| Zero-Shot           | Direct instruction without examples | Smart Irrigation        |
| Few-Shot            | Learn from examples                 | Smart Irrigation        |
| Chain-of-Thought    | Organize logical steps              | Robot Path Planning     |
| Persona Pattern     | Assign a professional role          | Drone Navigation        |
| Reverse Prompting   | Generate a prompt from requirements | Smart Irrigation        |
| Graph Prompting     | Represent relationships visually    | Smart Irrigation        |
| Active Prompting    | Ask questions before answering      | Smart Irrigation        |

## **7. EVALUATION CRITERIA**

The generated AI outputs are evaluated using three important factors.

| Criteria    | Description                                              |
| ----------- | -------------------------------------------------------- |
| Reasoning   | How logically the AI explains the problem and solution   |
| Correctness | Whether the generated information is technically correct |
| Token Usage | Number of tokens used to generate the response           |

**Reasoning:** Checks whether the AI follows a logical approach.

**Correctness:** Checks whether the technical information is accurate.

**Token Usage:** Measures the amount of text processed and generated by the AI. Lower token usage can reduce cost, but the answer must remain complete and correct.

## **8. SAMPLE PERFORMANCE EVALUATION**

The following table provides hypothetical evaluation scores out of 10 to demonstrate the comparison.

| Technique         | Reasoning /10 | Correctness /10 | Token Usage (Relative) |
| ----------------- | ------------- | --------------- | ---------------------- |
| Zero-Shot         | 7             | 8               | Low                    |
| Few-Shot          | 8             | 9               | Medium                 |
| Chain-of-Thought  | 9             | 9               | High                   |
| Persona Pattern   | 8             | 9               | Medium                 |
| Reverse Prompting | 8             | 8               | Medium                 |
| Graph Prompting   | 9             | 9               | Medium                 |
| Active Prompting  | 9             | 9               | High                   |


## **9. COMPARISON AND ANALYSIS**

Based on the sample evaluation:

1. **Zero-Shot Prompting:** Simple and quick for basic engineering questions.
2. **Few-Shot Prompting:** Produces consistent answers by following examples.
3. **Chain-of-Thought:** Helps AI organize complex problems into logical steps.
4. **Persona Pattern:** Provides professional and subject-specific explanations.
5. **Reverse Prompting:** Helps create effective prompts from project requirements.
6. **Graph Prompting:** Makes system architecture and relationships easier to understand.
7. **Active Prompting:** Collects missing information before generating an answer.

**Overall Analysis:**

- Chain-of-Thought is useful for logical engineering explanations.
- Few-Shot is useful for maintaining consistent output.
- Persona Pattern is useful for technical teaching.
- Graph Prompting is useful for understanding system connections.
- Active Prompting is useful when project requirements are incomplete.
- Zero-Shot uses fewer instructions and is suitable for simple tasks.
- Reverse Prompting helps users develop better prompts.

## **12. RESULT**

Seven advanced prompt engineering techniques were successfully studied and implemented using three engineering case studies: Smart Irrigation, Drone Navigation, and Robot Path Planning.

The techniques were evaluated based on reasoning, correctness, and token usage.

The experiment demonstrates that different prompting techniques produce different results depending on the engineering problem and the required output.

