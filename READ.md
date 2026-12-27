# Implementation of Robot Arm Simulation in Assembly Lines: Automated Safety Helmet Sorting Cell

## 📌 Project Overview
This project demonstrates the implementation of an automated robotic sorting cell designed for a safety helmet manufacturing assembly line. Simulated using **CoppeliaSim (formerly V-REP)**, the cell integrates an injection molding machine, a conveyor system, and an articulated robotic arm to sort safety helmets by color (**White**, **Blue**, and **Yellow**).

## 🎯 Objectives
- Analyze the impact of robotic arms on assembly line **efficiency, precision, and production speed**.
- Derive the **Denavit-Hartenberg (DH) parameters** and perform **Forward/Inverse Kinematics** calculations for the robotic arm.
- Simulate a realistic industrial manufacturing and sorting cell in **CoppeliaSim**.
- Evaluate the **advantages, disadvantages, and relevant issues** of industrial automation.

## 🏭 Simulation Cell Components
- **Software:** CoppeliaSim
- **Primary Equipment:**
  - Injection Molding Machine (`INJECTION MOLDING / NM 200`)
  - Conveyor Belt System (`conveyorSystem`)
  - Articulated Industrial Robotic Arm (Orange)
  - Color-Coded Sorting Bins: `WHITE` (`white_drop`), `BLUE` (`blue_drop`), and `YELLOW` (`yellow_drop`)
- **Safety & Environment:** Safety fencing, control panel, signal tower, signage, warehouse shelving, pallets, and operator figure.

## 📂 Repository Contents
- `/simulation/` — CoppeliaSim scene file (`.ttt`) and control scripts.
- `/media/` — Video demonstration of the simulation.
- `/report/` — Full 10-page project report.
- `/presentation/` — 15-slide project presentation.

## 🚀 How to Run the Simulation
1. Download and install [CoppeliaSim](https://www.coppeliarobotics.com/).
2. Clone or download this repository.
3. Open `simulation/helmet_sorting_cell.ttt` in CoppeliaSim.
4. Press the **Play (Start Simulation)** button to observe the automated helmet sorting cycle.

## 📚 References
1. [ROS 2 Humble & Webots Installation (Windows)](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Windows.html)
2. [MathWorks: Get Started with ROS 2](https://www.mathworks.com/help/ros/ug/get-started-with-ros-2.html)
3. [Cyberbotics (Webots)](https://cyberbotics.com/)
4. [Coppelia Robotics (CoppeliaSim)](https://www.coppeliarobotics.com/)
