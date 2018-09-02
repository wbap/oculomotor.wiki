# Background

Hackathons held by WBAI since 2015

| Year | Key Concept | Theme |
|:------:|:------------:|:------------:|
| 2015 | **The Central Hypothesis of WBA** <br> “The brain combines modules, each of which can be modeled with a machine learning algorithm, to attain its functionalities, so that combining machine learning modules in the way the brain does enables us to construct a generally intelligent machine with human-level or super-human cognitive capabilities.” | Compound machine learning |
| 2016 | **Open platform strategy** <br>Collaborating AI / ML engineers build and integrate AI on a platform. | Cognitive Architecture with LIS |
| 2017 | **Start learning from the brain** <br> Study knowledge (e.g., Allen Institute's data and the neocortical master algorithm framework) to implement brain-inspired architecture | Tactile mini Hackson <br> Hippocampus Hackathon |

The main concept of 2018 is the brain organ framework (standard external specification of the brain) and stub-driven development.

## Brain Organ Framework

WBAI is developing a brain organ framework as a specification of brain type AGI to map out:

* Connectivity of brain organs
* I/F of brain organs (information processing semantics)
* Capabilities of brain organs
* Tasks (tests)

## Stub-driven Development

Brain-inspired AGI cannot not be made in one morning.  In this approach, most of the brain organs are first made up of stubs (test code built in a rule base) and then some of them will be focused and replaced with machine learning modules. We will be able to pursue this approach while making division of labor.

Future R&D will proceed as follows:

1. Develop prototypes constrained by the brain organ framework
1. With constraints of the brain, refactor while enhancing and merging the prototypes
1. Combine modules dynamically

# Objective

This repository contains the sample code for the WBA Hackathon 2018. It is the first sample code of our stub-driven development.

Hackathon participants will make prototypes by replacing stubs with machine learning modules.

The hackathon deals with eye movement (oculomotor).

# Scope of this Repository

To provide
* CPU-based Docker file
* Modules constrained with the brain architecture
* Features and pattern matching not based on DL

Not to provide
* GPU-based Docker file (to avoid nvidia-docker or CUDA installation)
* Implementation of reinforcement learning algorithm
* Use of image features by Deep Learning