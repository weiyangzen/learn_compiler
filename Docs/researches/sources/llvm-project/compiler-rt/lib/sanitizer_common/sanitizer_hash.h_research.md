# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_hash.h

## Purpose
`sanitizer_hash.h` provides small MurMur2-style incremental hash builders for sanitizer runtime data structures. It avoids dependencies on external hashing libraries.

## Important APIs/Data Structures
`MurMur2HashBuilder` hashes 32-bit chunks into a `u32` result. `MurMur2Hash64Builder` hashes 64-bit chunks into a `u64` result. Both expose constructors with optional initial values, `add`, and `get`.

## Control Flow
Each `add` mixes a chunk using MurMur constants, shifts, xor, and multiplication. `get` finalizes the current hash state by applying final avalanche mixing and returns a value without mutating the original state.

## Dependencies
The header includes `sanitizer_internal_defs.h` for fixed-width integer aliases.

## Integration Points
Runtime components that need deterministic hashing of stack IDs, metadata, or report tokens can use these builders. The classes are header-only and live in the `__sanitizer` namespace.

## Risks
The functions are not cryptographic and should only be used for internal hashing. Callers must feed consistently sized chunks and define their own serialization order. The 32-bit and 64-bit builders use different constants and are not interchangeable.

## Test/Build Signals
Unit tests should verify stable outputs for known sequences, effect of initial seed values, and consistency across compilers/platform integer widths.
