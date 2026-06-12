# Research: sources/linux/arch/x86/coco/tdx/Makefile

## Purpose
This Makefile fragment defines the x86 TDX guest object composition. It declares which compilation units make up the `arch/x86/coco/tdx` built-in object set.

## Important APIs/Data Structures
- Build rule: `obj-y += debug.o tdcall.o tdx.o tdx-shared.o`.
- No runtime APIs or data structures are defined here; the important artifact is the object list itself.

## Control Flow
At build time, Kbuild always includes four objects in this directory’s built-in output: `debug.o`, `tdcall.o`, `tdx.o`, and `tdx-shared.o`. That means debug-print helpers, low-level TDCALL stubs, shared hypercall/accept helpers, and the main TDX guest runtime all ship together when this directory is enabled.

## Dependencies
- Depends on Kbuild recursion from the parent x86 confidential-computing build rules.
- Implicitly ties together the assembly stubs in `tdcall.S` with the C entry points in `tdx.c` and `tdx-shared.c`.

## Integration Points
- This file is the build integration point for the TDX guest subset of `arch/x86/coco`.
- It determines that the debug and shared helper objects are available to `tdx.c` without separate config gating in this directory.

## Risks
- Because all four objects are unconditional within this directory, missing symbol mismatches will fail the link rather than degrade gracefully.
- Any future file split requires updating this list; otherwise code may silently stop building into the kernel.

## Test/Build Signals
- Primary signal is successful Kbuild compilation/linking of the TDX guest objects.
- Link failures or missing exported symbols between these four objects are the expected failure mode.
