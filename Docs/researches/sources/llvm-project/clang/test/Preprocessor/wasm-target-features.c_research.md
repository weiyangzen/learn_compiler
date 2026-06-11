# Research: sources/llvm-project/clang/test/Preprocessor/wasm-target-features.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/wasm-target-features.c`
Purpose: validates WebAssembly target-feature macros for individual `-m*` toggles and `-mcpu=` presets. It checks positive macros like `__wasm_atomics__`, `__wasm_simd128__`, `__wasm_bulk_memory__`, etc., as well as absence for `mvp`, partial defaults for `generic`, broad enablement for `bleeding-edge`, and opt-out with `-mno-simd128`. Integration role is target-feature propagation from driver/CPU model to predefines. Risk is preset drift: CPU feature bundles must stay synchronized with macro emission.
