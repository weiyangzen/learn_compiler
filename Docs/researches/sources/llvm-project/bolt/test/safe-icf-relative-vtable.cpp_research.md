# Research: sources/llvm-project/bolt/test/safe-icf-relative-vtable.cpp

## Purpose
This test verifies safe identical code folding can fold equivalent virtual functions even when binaries use relative vtables.

## Important APIs/data structures
Class `TT` defines virtual methods `foo` and `bar` with identical bodies. `main` calls both methods.

## Control flow
`main` constructs `TT` and returns the sum of virtual calls. The test is interested in BOLT analysis rather than runtime output.

## Dependencies
It uses `%clang`, `%cxxflags`, `-fno-rtti`, optional `-fexperimental-relative-c++-abi-vtables`, `llvm-bolt --icf=safe`, `--debug-only=bolt-icf`, and an asserts-enabled build.

## Integration points
The fixture targets BOLT safe ICF reference-taken checks for both absolute and relative vtable encodings.

## Risks
Relative vtable entries could be mistaken for address-taken references, causing missed folds, or ignored unsafely, causing incorrect folds elsewhere.

## Test/build signals
`FileCheck` expects `bar` folded into `foo` and does not expect a skip message for reference-taken `bar`.
