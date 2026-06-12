# Research: sources/linux/tools/testing/selftests/powerpc/include/instructions.h

## Purpose
Collects raw PowerPC instruction encodings and helper macros used by selftests that inspect or emit specific instructions.

## Important APIs/Data Structures
Defines constants such as `PPC_INST_COPY_FIRST` and many instruction-construction macros for loads, stores, prefixed forms, and feature probes.

## Control Flow
No executable control flow; C and assembly tests use constants to compare trapped instructions or emit raw instruction words.

## Dependencies
Depends on compiler support for integer constants and PowerPC tests including it in instruction-aware code.

## Integration Points
Used by alignment tests and other low-level suites to avoid duplicating opcode encodings.

## Risks
A single wrong bit mask or opcode constant can make signal-context tests pass/fail for the wrong instruction.

## Test/Build Signals
Build success shows constants are syntactically valid; runtime instruction-trap tests validate the encodings.
