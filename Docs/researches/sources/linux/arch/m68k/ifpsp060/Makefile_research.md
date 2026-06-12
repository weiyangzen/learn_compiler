# Research: sources/linux/arch/m68k/ifpsp060/Makefile

## Purpose
Defines the object list for the 68060 integer/FPSP support package sample integration code.

## Important APIs/Data Structures
- `obj-y := fskeleton.o iskeleton.o os.o`.
- SPDX marker is GPL-2.0-or-later.

## Control Flow
- No executable control flow.
- Kbuild always includes the FPSP skeleton, ISP skeleton, and shared OS call-out implementation objects together for this directory.

## Dependencies
- Depends on Kbuild and the presence of the three listed source files.

## Integration Points
- This is the build-level aggregation point for the sample 68060 software package integration layer.
- Ties together floating-point exception call-outs, integer exception call-outs, and memory-access helpers.

## Risks
- The file is simple; the main risk is that these are sample skeletons, so including them without replacement may leave placeholder behavior in a real kernel.

## Test/Build Signals
- Successful object resolution is the main build signal.
- No test targets or conditional feature switches are defined here.
