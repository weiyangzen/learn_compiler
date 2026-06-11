# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsWebAssembly.def

Source group: `group-004786-f84bad7c458e`
Grouped report: `Docs/researches/groups/group-004786-f84bad7c458e_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsWebAssembly.def`
- Purpose: WebAssembly-specific builtin database for Clang, covering core memory ops, feature-gated extensions, SIMD, relaxed SIMD, fp16, exception handling, atomics, reference types, and table operations.
- Important symbols/configuration:
  - Like VE, it defines a `TARGET_BUILTIN` fallback to `BUILTIN`.
  - Plain `BUILTIN` is used for always-available builtins; `TARGET_BUILTIN(..., FEATURE)` ties entries to target features such as `bulk-memory`, `exception-handling`, `atomics`, `nontrapping-fptoint`, `simd128`, `relaxed-simd`, `fp16`, `reference-types`, and `gc`.
  - Comments call out semantic subtleties, e.g. `__builtin_wasm_memory_size` is intentionally not `"c"` because it must be ordered with `memory.grow`.
  - Some reference-type/table builtins use custom type checking (`t` attribute) because the builtin type strings cannot fully express the required WebAssembly reference/address-space types.
- Dependencies: relies on the common builtin macro contract and Clang’s builtin type encoding. Feature strings must match WebAssembly target-feature handling elsewhere in the toolchain.
- Integration role: this file exposes frontend entry points for wasm instructions and proposal features that do not map cleanly to portable C/C++. The signatures and attributes influence semantic checks and whether codegen may assume purity, trapping, or special typing.
- Risks:
  - Feature-gated builtins are easy to expose incorrectly if feature names or availability checks drift.
  - Custom-typed reference/table builtins depend on extra Sema logic, so the declaration here is only part of the contract.
  - SIMD/fp16 sections are large and repetitive enough for signature mismatches to slip in.
- Study notes:
  - Read by feature block: memory/TLS, exceptions/atomics, scalar numeric conversions, SIMD, relaxed SIMD, fp16, then reference/table builtins.
  - Pay attention to attribute letters: they carry optimization and semantic meaning, not just documentation.
  - The comments around reference types are especially important because the declared `void*`-like signatures are not the full typing story.
