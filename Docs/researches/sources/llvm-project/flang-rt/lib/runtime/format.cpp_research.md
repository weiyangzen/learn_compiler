# Research: sources/llvm-project/flang-rt/lib/runtime/format.cpp

## Purpose
Centralizes explicit template instantiation for `FormatControl` over the concrete I/O statement state classes used by formatted Fortran I/O.

## Important APIs/Data Structures
Instantiates `FormatControl` for external formatted input/output, internal formatted input/output, and child formatted input/output statement states.

## Control Flow
There is no runtime control flow in this file beyond template instantiation. The compiler emits code for the listed `FormatControl` specializations here.

## Dependencies
Includes `flang-rt/runtime/format-implementation.h`, which contains the actual format parser/control implementation and state type declarations.

## Integration Points
Formatted I/O states in `io-api.cpp` and related runtime files rely on these instantiations to avoid duplicate template emission and provide linkable definitions.

## Risks
Adding a new formatted I/O state without adding an instantiation here can cause link failures or duplicate code elsewhere. Removing an instantiation can break builds even if no local code changes.

## Test/Build Signals
Primary signal is link success for formatted I/O users. Behavioral tests should cover external, internal, and child formatted input/output to ensure the instantiated code paths are reachable.
