# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/gba.json

## Purpose
Defines a custom Rust target specification for Game Boy Advance builds using `thumbv4-none-agb`.

## Important APIs/data structures
- JSON target fields: `arch`, `cpu`, `data-layout`, `llvm-target`, `os`, `env`, `vendor`
- ABI controls: `abi-blacklist`, `linker`, `linker-flavor`, `pre-link-args`
- Runtime model: `panic-strategy = "abort"`, `relocation-model = "static"`, `executables = true`
- Feature flags: `+soft-float,+strict-align`

## Control flow
No runtime flow exists. Rust/Cargo consume this JSON as static target metadata during compilation.

## Dependencies
- Depends on Rust custom-target support.
- Assumes the presence of `arm-none-eabi-ld` and a `linker.ld` script.

## Integration points
- Allows `stdarch` or related examples/tests to target GBA-like bare-metal environments.
- Encodes non-host build behavior for a no-OS, abort-on-panic target.

## Risks
- Custom target specs drift easily as compiler expectations evolve.
- The static linker and linker-script assumptions must match the actual build environment.
- `atomic-cas = false` and no-std constraints limit what code can execute on this target.

## Test/build signals
- Build-time only signal: successful target parsing and linking.
- There are no direct runtime tests in this file.
