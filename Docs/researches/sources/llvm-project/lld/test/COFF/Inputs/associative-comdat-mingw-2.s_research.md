# Research: sources/llvm-project/lld/test/COFF/Inputs/associative-comdat-mingw-2.s

## Purpose
Provides MinGW-style `.linkonce discard` COMDAT sections for text and xdata to test associative or sorted COMDAT behavior.

## Important APIs/Data Structures
Defines `.xdata$foo`, `.xdata$bar`, `.xdata$baz` linkonce sections with constants, plus global function COMDATs `foo` and `bar` in `.text$foo` and `.text$bar`.

## Control Flow
The assembler emits multiple linkonce sections; COFF/MinGW tests link them with another object to validate selection and retention ordering.

## Dependencies
Depends on COFF assembly `.linkonce`, section suffix sorting, and `.def` symbol metadata.

## Integration Points
Integrated into MinGW associative COMDAT tests that mimic GCC/binutils output.

## Risks
The absence of a `baz` function while `.xdata$baz` exists is likely intentional test shape; adding one could change coverage. Section names and suffixes are semantically important.

## Test/Build Signals
Successful `llvm-mc` assembly and linker checks on retained/discarded xdata are the main signals.
