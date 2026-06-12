# Research: sources/llvm-project/flang-rt/lib/runtime/copy.h

## Purpose
Declares runtime support for copying one descriptor element into uninitialized storage while duplicating dynamic derived-type components.

## Important APIs/data structures
Declares `RT_API_ATTRS void CopyElement(const Descriptor &to, const SubscriptValue toAt[], const Descriptor &from, const SubscriptValue fromAt[], Terminator &)`. The API uses `Descriptor` and subscript arrays to identify individual source and destination elements.

## Control flow
The header has no executable control flow. It documents the semantic contract: the destination storage is uninitialized, and allocatable/automatic components of derived types are duplicated rather than merely pointer-copied.

## Dependencies
Includes `flang-rt/runtime/descriptor.h`, which supplies `Descriptor`, `SubscriptValue`, and `Terminator` declarations required by the signature.

## Integration points
Included by `copy.cpp` and by runtime code that needs deep element copying without normal Fortran assignment side effects. The interface is intentionally narrow and descriptor-based.

## Risks
Callers must not use this as general assignment into initialized storage; doing so could leak or overwrite existing dynamic components. Subscript arrays must be valid for the supplied descriptors and element sizes/types must match.

## Test/build signals
Header-level build signal is successful inclusion from both implementation and callers. Behavioral tests belong with `copy.cpp` and should distinguish deep copy from shallow descriptor copying. No local build or test was run for this research note.
