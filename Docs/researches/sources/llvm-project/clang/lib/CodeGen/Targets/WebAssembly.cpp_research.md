# Research: sources/llvm-project/clang/lib/CodeGen/Targets/WebAssembly.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/WebAssembly.cpp`
- Purpose: implements WebAssembly-specific ABI tweaks on top of `DefaultABIInfo`, especially empty/single-element aggregate handling, experimental multivalue expansion, varargs, and wasm import/export attributes.
- Important symbols: `WebAssemblyABIInfo::classifyArgumentType()` / `classifyReturnType()` ignore empty aggregates, scalarize single-element structs, and `getExpand()` aggregates for `ExperimentalMV`; `EmitVAArg()` uses 4-byte slots; `WebAssemblyTargetCodeGenInfo::setTargetAttributes()` maps frontend attrs to `"wasm-import-module"`, `"wasm-import-name"`, `"wasm-export-name"`, and `"no-prototype"`.
- Dependencies: `WebAssemblyABIKind`, Clang wasm attrs, `SwiftABIInfo`, default ABI helper routines.
- Integration role: chosen by `createWebAssemblyTargetCodeGenInfo()` to shape both LLVM IR signatures and wasm-specific function attributes consumed later by the backend/toolchain.
- Risks: multivalue aggregate expansion explicitly skips records with bitfields, so behavior differs sharply by field form. The `"no-prototype"` attribute is attached only for declarations without a body and without a prototype, which is a narrow frontend/backend contract.
- Study notes: the file is a good example of Clang layering a mostly-default ABI with a few IR-signature rewrites rather than reimplementing full calling-convention logic.
