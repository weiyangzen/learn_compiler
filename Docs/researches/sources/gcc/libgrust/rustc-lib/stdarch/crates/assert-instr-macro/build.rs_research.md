# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/assert-instr-macro/build.rs

## Purpose
Sets a conditional compilation flag indicating whether the proc-macro crate is being built in an optimized profile.

## Important APIs/data structures
- Environment reads: `OPT_LEVEL`, `PROFILE`
- Cargo directives: `cargo:rerun-if-changed=build.rs`, `cargo:rustc-cfg=optimized`

## Control flow
The build script emits a rerun rule, parses optimization context from environment variables, and emits `cfg(optimized)` when building in `release` or at optimization level 2 or higher.

## Dependencies
- Depends on Cargo build-script environment variables.

## Integration points
- The proc macro uses `cfg!(optimized)` to decide whether to emit instruction-assertion shims.
- Lets downstream tests skip fragile disassembly assertions in unoptimized builds.

## Risks
- Ties behavior to Cargo profile naming and optimization-level conventions.
- If build profiles change unexpectedly, instruction assertions may silently stop or start running.

## Test/build signals
- Build-time only signal: the emitted cfg alters downstream macro expansion behavior.
