# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidGotoCheck.h

## Purpose
Declares the C++ check discouraging `goto` flow control.

## Important APIs/data structures
Stores `IgnoreMacros`, gates on C++, and overrides option storage, matcher registration, and diagnostics.

## Control flow
The option determines whether fully macro-origin gotos are considered by the implementation matcher.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and CppCoreGuidelines module registration.

## Risks
The header does not expose policy knobs for allowed goto shapes beyond macro suppression.

## Test/build signals
Build plus option-roundtrip tests should validate the class contract.

## Additional scope note
The header exposes macro suppression as the only option; the more nuanced forward-jump/nested-loop exception remains fixed implementation policy. The diagnostic note for the target label is therefore an implementation detail built on this small interface, not a separate configurable behavior.
