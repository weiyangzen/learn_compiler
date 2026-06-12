# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-gen/src/main.rs

## Purpose
This executable parses `neon.spec` and generates ARM and AArch64 NEON wrapper code plus matching tests under the repository’s `core_arch` output tree.

## Important APIs/Data Structures
- Type-expansion tables like `UINT_TYPES`, `INT_TYPES`, and `FLOAT_TYPES`.
- Mapping helpers: `type_len`, `type_to_suffix`, `type_to_global_type`, `type_to_ext`, `values`, `map_val`.
- Code emitters: `gen_aarch64`, `gen_arm`, `gen_test`, `expand_intrinsic`.
- `main() -> io::Result<()>`, which orchestrates parsing and file output.

## Control Flow
`main` reads an input spec path from argv or defaults to `neon.spec`. It initializes per-section state, builds large output strings for ARM and AArch64 modules plus test modules, and then scans the spec line-by-line. Section markers reset the active state, variable assignments update it, `validate` records test vectors, and `generate` expands wildcard types into concrete intrinsic names. For each concrete type pair, the code calls either `gen_arm` or `gen_aarch64`, appends generated wrapper and test snippets, and finally writes `generated.rs` files into `OUT_DIR/src/arm/neon` and `OUT_DIR/src/aarch64/neon`.

## Dependencies
- Standard library I/O, env, and path utilities.
- The repository’s output-tree convention set by `OUT_DIR`.

## Integration Points
Generated files import `stdarch_test::assert_instr` and `simd_test`, so this generator is upstream of both codegen verification and runtime intrinsic tests. Its emitted command comments document the intended regeneration workflow for contributors.

## Risks
- The parser is ad hoc and string-based; malformed spec lines lead to panics.
- Type-mapping tables are duplicated knowledge that must stay in sync with actual intrinsic/vector types.
- The generated output is not automatically rustfmt’d because formatting is commented out.

## Test/Build Signals
Generated files embed “do not modify” banners and a regeneration command. The emitted tests show the generator is expected to produce self-checking output, not just wrappers.
