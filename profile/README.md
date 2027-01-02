![Seventeen robot dogs walking on one network](dogs.gif)

# Robot simulation in your browser

Open a robot, repair its file, push it over, teach it to walk. Nothing to install and no GPU: the physics is MuJoCo, and it runs on your own computer at **[urdfbase.com](https://urdfbase.com)**.

| | |
|---|---|
| **[Teach a robot to walk](https://urdfbase.com/reinforcement-learning-robotics/)** | reinforcement learning in a browser tab, for 30 robot dogs and humanoids or your own |
| **[Walk a robot dog](https://urdfbase.com/robot-dog-simulator/)**, **[a humanoid](https://urdfbase.com/humanoid-robot-simulator/)** | steer it, shove it, open your own URDF |
| **[Look inside a URDF](https://urdfbase.com/viewer/)**, **[repair it](https://urdfbase.com/urdf-editor/)**, **[convert it](https://urdfbase.com/convert/)** | URDF, Xacro, MJCF, SDF and USD |
| **[Drive a robot with Usher](https://urdfbase.com/usher/)** | an alternative to Nav2 with nothing to tune, free on your robot for 30 days |
| **[Tune a drone](https://urdfbase.com/drone-pid-tuning/)** | PX4, ArduPilot and Betaflight |
| **[Find a robot arm](https://urdfbase.com/palletizing-robot/)** | which one can stack your boxes, and [what the cell costs](https://urdfbase.com/industrial-robot-cost/) |

### Here

**[robot-localization-benchmark](https://github.com/urdfbase/robot-localization-benchmark)**: the kidnapped robot problem for ROS 2, measured on recordings of real robots. AMCL of Nav2 and [Usher](https://urdfbase.com/usher/), 72 carries, every answer public, and room for your own localizer. Also on [Hugging Face](https://huggingface.co/spaces/urdfbase/robot-localization-benchmark), played.

**[Robot simulator](https://huggingface.co/spaces/urdfbase/robot-simulator)**: 27 humanoids and 17 robot dogs on the two networks below. Steer one, shove it, throw a ball at it, all in the tab.

**[humanoid-locomotion-policy](https://github.com/urdfbase/humanoid-locomotion-policy)**: one walking policy for 27 humanoid robots, from a 3 kg OP3 to Unitree G1, Apollo and a 182 kg Atlas. Fifteen of them it had never met. Also on [Hugging Face](https://huggingface.co/urdfbase/humanoid-locomotion-policy).

![Twenty-seven humanoid robots walking on one network](humanoids.gif)

**[quadruped-locomotion-policy](https://github.com/urdfbase/quadruped-locomotion-policy)**: one walking policy for 17 robot dogs, from Unitree Go2 to Spot and ANYmal. ONNX, MuJoCo, a few lines of Python. Also on [Hugging Face](https://huggingface.co/urdfbase/quadruped-locomotion-policy).

Do you build robots? [We can teach it to walk](https://urdfbase.com/robot-training-service/), or write to hello@urdfbase.com
