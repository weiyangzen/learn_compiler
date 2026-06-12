# Research: sources/llvm-project/lld/test/wasm/lit.local.cfg

## Purpose
This file configures lit for the WebAssembly lld test directory, gating the directory on wasm support and setting recognized test suffixes.

## Important APIs/Data Structures
- The key data structure is lit `config`: it marks the directory unsupported without the `wasm` feature and sets suffixes to `.test`, `.yaml`, `.ll`, and `.s`.

## Control Flow
- lit evaluates the `wasm` feature guard first; if absent it marks the directory unsupported, then it constrains discoverable test suffixes.

## Dependencies
- Tool dependencies are implicit; no per-file `RUN:` line invokes a command.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- It is integrated indirectly: companion tests consume the IR/assembly/configuration and expose any regression through their own FileCheck expectations.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The main risk is silent drift between the encoded fixture and linker behavior when command-line flags or wasm object yaml formatting changes.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- Build/test signal is lit discovery itself: the directory is active only when `wasm` is available, and these suffixes define which files lit will execute.
