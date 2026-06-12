# Research: sources/gcc/libgrust/rustc-lib/stdarch/examples/Cargo.toml

## Purpose
This manifest defines the `stdarch_examples` crate and wires up example binaries demonstrating runtime dispatch and wasm-specific APIs.

## Important APIs/Data Structures
- Dependencies on `core_arch`, `std_detect`, `quickcheck`, and `rand`.
- `[[bin]]` entry for `hex`.
- `[[example]]` entry for `wasm` with `crate-type = ["cdylib"]`.

## Control Flow
The manifest separates a normal binary (`hex`) from a wasm-focused cdylib example. Property testing and benchmarking support come from `quickcheck` and `rand`.

## Dependencies
- Internal crates `core_arch` and `std_detect`.
- External testing helpers.

## Integration Points
The examples consume the same runtime detection and intrinsic APIs that the rest of the repository defines and verifies, providing user-facing demonstration code.

## Risks
- Example buildability depends on nightly features used in the source files.

## Test/Build Signals
Declaring `wasm` as a `cdylib` and `hex` as a binary shows the examples are meant for materially different build targets and workflows.
