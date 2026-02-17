# Guaranteed corruption-free data sharing between concurrent threads without blocking or locks in a surgical robot library 

## What is this?

This repository contains two peer-reviewed publications describing the
development of a software component that enables speedy lock-free
sharing of state information between concurrent threads (one writer and
N readers) in a surgical robot system. The mechanism is guaranteed via
by-hand mathematical proof to be correct and free of bugs that would
cause data corruption.

## Documentation

The first paper is titled

*"Proving the Correctness of Concurrent Robot Software"*

and was presented at IEEE Conference on Robotics and Automation in
2012. The paper describes the Computer-Integrated Surgical Systems and
Technology (CISST) library for the Surgical Assistant Workstation
(SAW) platform to give context. It also details the software component
of interest -- a specialized ring buffer with a constantly running
writer thread -- and the application of the History for Local
Rely-Guarantee (HLRG) formal logic used to develop safety guarantees.

Abstract:

Component-based software has been proposed as a method-
ology for improving software reuse and has increasingly been
adopted by robot software developers. At the same time, robot
systems typically have real-time performance requirements and
performance gains can often be obtained by multi-threading.
It is challenging, however, to create correct multi-threaded
software, especially when standard mutual exclusion primitives,
such as mutexes and semaphores, are eschewed in favor of
more efficient, lock-free mechanisms. It is even more difficult
to find these errors, as they can remain dormant for years
until triggered by just the “right” conditions. Our approach,
therefore, is to apply Formal Methods to reason about the
correctness of these mechanisms. As a first step, we adopted
a recently-developed program logic called History for Local
Rely/Guarantee (HLRG) and applied it to prove the correctness
(after first finding and fixing an error) of one such mechanism
in the open source cisst software package. This strategy is not
specific to cisst and can be applied to other packages.

The second paper is titled

*"Applying Mathematical Logic to Create Zero-Defect Software"*

It was published in the Johns Hopkins University Technical Digest in
2013. This paper presents the same research as the first, but in
additional detail, using a tutorial style to show the steps of the
manual proof and the development of necessary lemmas. It identifies a
latent bug discovered in the code during the proving process, the
remediation of that bug, and the development of a guarantee that there
are no more bugs in this component of the library.

Abstract:

This article introduces formal methods (FM) approaches in the context
of zero-defect software development and also presents a tutorial-style
case study in which we apply a program logic called History for Local
Rely/ Guarantee (HLRG) to create a zero-defect software component for
a surgical robot software library. During this analysis, we found a
bug in the system that could adversely affect safety. We demonstrate
the additional utility of incorporating FM into the design process by
fixing the bug and proving that no more bugs exist in that component
that could impact the property we were analyzing.

## About me

Work/projects: https://www.linkedin.com/in/ykouskoulas

Publications:  https://orcid.org/0000-0001-7347-7473

This repo:     https://github.com/ykouskoulas/medrobot-concurrency-proof
