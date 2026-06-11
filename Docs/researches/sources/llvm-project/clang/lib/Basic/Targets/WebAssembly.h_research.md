# Research: sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.h`
- Purpose: Declares WebAssembly target state and ABI/data-layout conventions for wasm32/wasm64.
- Important symbols/configuration: `WebAssemblyAddrSpaceMap` reserves dummy `wasm_funcref = 20`; feature state is stored in many booleans plus `SIMDLevel`; constructor sets quad `long double`, 128-bit preferred alignment, unaligned access, and WALI-specific `long`/`size_t` handling.
- Dependencies/integration: Overrides feature parsing, ABI getters/setters, builtin lookup, integer type selection for 64-bit typedef families, calling convention checks, and frontend `adjust()`.
- Risks/study notes: `setABI()` only accepts `"mvp"` and `"experimental-mv"`; `useFP16ConversionIntrinsics()` flips based on real FP16 support; wasm32 vs wasm64 mainly diverge in subclass constructors, so cross-check data layout and type widths there.
