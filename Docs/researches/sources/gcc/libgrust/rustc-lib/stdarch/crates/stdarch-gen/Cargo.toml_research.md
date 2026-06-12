# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-gen/Cargo.toml

## Purpose
This manifest defines `stdarch-gen`, a small code-generation utility crate used to turn the NEON specification file into generated Rust source.

## Important APIs/Data Structures
- Package metadata: name `stdarch-gen`, edition `2018`.
- No third-party dependencies.

## Control Flow
The manifest indicates this generator is intentionally self-contained. Its runtime logic lives entirely in `src/main.rs`.

## Dependencies
- Rust standard library only.

## Integration Points
The comments embedded in generated output point back to this crate and its command line, so this manifest is part of the regeneration workflow for ARM/AArch64 NEON sources.

## Risks
- With no dependencies and no build script, most risk sits in the generator source rather than the manifest.

## Test/Build Signals
The absence of dependencies and the dedicated crate identity show generation is meant to be deterministic and lightweight.
