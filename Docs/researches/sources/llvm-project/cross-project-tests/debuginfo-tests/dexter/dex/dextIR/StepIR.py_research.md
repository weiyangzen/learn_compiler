# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/dextIR/StepIR.py

## Purpose
Dexter intermediate representation model. Module documentation begins: Classes which are used to represent debugger steps..

## Important APIs/Data Structures
- class StopReason extends Enum at line 19; key methods: no methods.
- class StepKind extends Enum at line 27; key methods: no methods.
- class StepIR at line 39; key methods: __init__, __str__, num_frames, current_frame, current_function, current_location.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Notable call sites include: format, len, dumps, str, LocIR.

## Dependencies
- imports json
- imports collections (OrderedDict)
- imports typing (List)
- imports enum (Enum)
- imports dex.dextIR.FrameIR (FrameIR)
- imports dex.dextIR.LocIR (LocIR)
- imports dex.dextIR.ProgramState (ProgramState)

## Integration Points
- Connects to Dexter package modules: dex.dextIR.FrameIR, dex.dextIR.LocIR, dex.dextIR.ProgramState.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
