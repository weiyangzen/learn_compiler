# Research: sources/linux/rust/syn/sealed.rs

## Purpose
This file defines an internal sealed trait used by lookahead-related parsing APIs to prevent external implementations.

## Important APIs/data structures
- `sealed::lookahead::Sealed` is a `Copy` supertrait marker under the `parsing` feature.

## Control flow
There is no runtime control flow. The trait exists solely as a compile-time bound that confines implementations to Syn-controlled types.

## Dependencies
It has no external dependencies beyond conditional compilation.

## Integration points
The `lookahead` module can use this sealed trait to restrict which types participate in lookahead behavior, preserving API invariants around peeking.

## Risks
Because it is tiny and internal, the main risk is accidental public exposure or feature-gate mismatch. Removing or weakening sealing would allow downstream implementations that Syn cannot validate.

## Test/build signals
Compilation under the parsing feature is the primary signal. The file should remain dependency-free and should not require runtime tests.
