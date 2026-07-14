# Platformer

In this unique platformer game, players must simultaneously control both the keyboard and a brain-computer interface (BCI) to successfully navigate and complete the game. The BCI employs a visually-evoked potential (VEP) paradigm, where specific visual cues trigger brain responses that are translated into in-game actions. By strategically coordinating attention and mental focus on the visual cues while also managing keyboard controls, players guide their characters through challenging levels and overcome obstacles. This gameplay experience combines traditional input methods with the possibilities of BCI technology, offering players a novel way to interact with the game world.

## Requirements

- A Windows computer with built-in Bluetooth or a Bluetooth adapter
- One of the following BCI headsets:
  - [Unicorn Hybrid Black](https://www.gtec.at/product/unicorn-hybrid-black-bci-platform/)
  - [Unicorn BCI Core-8](https://www.gtec.at/product/unicorn-bci-core-8-eeg-device-for-high-quality/)
  - [Unicorn BCI Core-4 Headband](https://www.gtec.at/product/unicorn-bci-core-4-headband/)

A built-in simulator (device serial `UN-0000.00.00`) is also available if you don't have a device yet.

## Download and Open

1. Go to the [latest release](../../releases/latest) of this repository.
2. Download the newest `GtecPlatformer_<version>.zip` file attached to the release (the version number changes with each release).
3. Extract the zip file.
4. Run `platformer.exe`.
5. Select your Unicorn device (or the simulator serial `UN-0000.00.00` if you don't have a device) and click "connect".

## Gameplay

Select your device and click 'connect'.

![drawing](IMG/ConnectionPlatformer.png)

Wait until the electrodes in the signal quality check in the upper right corner turned green. In order to be able to control the BCI you have to perform a training. Click 'Start Training' to start the training. Concentrate on the flashing object.

![drawing](IMG/Training.png)

After the training session is finished, the dot in the upper right corner will change color to indicate the quality of the training run. A good training turns the dot green, an acceptable training turns it yellow, and a bad training run turns it red. Click 'Continue' to start the game, or 'Retrain' if you want to repeat the training to improve performance.

The goal of the game is to collect all coins and reach the finish area. You move the avatar with the arrow keys of the keyboard. You can only collect all coins if you are able to focus on the flickering items and destroy them with the BCI. Only if you can control both the keyboard and the BCI are you able to accomplish the game.

![drawing](IMG/TrainingCompleted.png)

![drawing](IMG/Scene1.png)

Be careful not to get too close to the edge of this small world, or you might fall off. Stay at a safe distance to finish the game successfully. If you do fall, don't worry, the game will start again automatically.

![drawing](IMG/Fall.png)

The finish area is the brightly colored area at the end of the map.

![drawing](IMG/Goal.png)
