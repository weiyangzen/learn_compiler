# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABIMips.h

## Purpose
Declares the lightweight Mips ABI plugin aggregator class used to expose initialization and termination hooks for concrete Mips ABI variants.

## Important APIs/data structures
`ABIMips` contains only static `Initialize` and `Terminate` methods. It has no instance state and does not derive from `ABI`.

## Control flow
The implementation delegates lifecycle work to `ABISysV_mips` and `ABISysV_mips64`. This header intentionally contains no ABI selection or register logic.

## Dependencies
The header has only an include guard and no external includes, keeping it independent from LLDB private types.

## Integration points
`ABIMips.cpp` includes this header and participates in the Mips ABI plugin lifecycle. Concrete ABI factories live in other Mips source files not listed in this work item.

## Risks
The class can be confused with a concrete ABI implementation, but it is only an aggregator. New concrete variants require `.cpp` lifecycle changes.

## Test/build signals
Compilation validates the header/implementation signatures. Runtime behavior is tested indirectly by concrete Mips ABI registration through the aggregator.
