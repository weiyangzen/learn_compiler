# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-gen/neon.spec

## Purpose
This file is the declarative source-of-truth for generating many ARM/AArch64 NEON intrinsic wrappers and their tests.

## Important APIs/Data Structures
- Section syntax introduced by `///`.
- Variables such as `name`, `fn`, `arm`, `aarch64`, `a`, `b`, `link-arm`, and `link-aarch64`.
- Commands `validate ...` and `generate ...`.
- Symbolic values like `TRUE`, `FALSE`, `MIN`, `MAX`, and `FF`.

## Control Flow
The generator reads this file sequentially. A `///` line starts a new intrinsic section and resets accumulated state. Variable assignments define the wrapper metadata and test vectors. Each `validate` line captures one expected test case, and each `generate` line expands wildcard type groups into concrete intrinsic instantiations. The file therefore drives both emitted APIs and emitted tests.

## Dependencies
- Parsed directly by `stdarch-gen/src/main.rs`.

## Integration Points
Generated files in `core_arch/src/arm/neon` and `core_arch/src/aarch64/neon` are derived from this specification. Verification and `stdarch_test` assertions depend on the generated functions and test names matching the conventions encoded here.

## Risks
- The format is intentionally “not very intelligently parsed,” so malformed lines can cause silent misgeneration or panics.
- Semantic correctness depends on handwritten expected vectors and intrinsic naming conventions.

## Test/Build Signals
The large amount of inline commentary documents the generation contract. The paired generated tests provide downstream validation of the spec entries.
