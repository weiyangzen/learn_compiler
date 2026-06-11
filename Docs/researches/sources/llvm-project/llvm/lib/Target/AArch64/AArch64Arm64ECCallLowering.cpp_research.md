# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Arm64ECCallLowering.cpp

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Arm64ECCallLowering.cpp`
- **Purpose:** IR `ModulePass` that rewrites Arm64EC external/indirect calls so cross-architecture calls go through runtime helpers and synthesized thunks; it also absorbs Control Flow Guard handling.
- **Key symbols/config:** hidden flags `arm64ec-lower-direct-to-indirect` and `arm64ec-generate-thunks`; `ThunkArgTranslation`, `ThunkArgInfo`; thunk builders `buildExitThunk`, `buildEntryThunk`, `buildGuestExitThunk`, `buildPatchableThunk`; call rewriter `lowerCall`; module driver `runOnModule`.
- **ABI/config logic:** `getThunkType`, `getThunkRetType`, `getThunkArgTypes`, and `canonicalizeThunkType` derive paired Arm64/X64 signatures, encode thunk names, special-case `sret+inreg`, variadics, small FP/integer/aggregate cases, and decide direct vs bitcast vs pointer-indirect translation.
- **Dependencies/integration:** uses LLVM IR APIs, COFF support, Arm64EC mangling (`getArm64ECMangledFunctionName`), calling convention enums, and runtime globals such as `__os_arm64x_check_icall_cfg`, `__os_arm64x_check_icall`, `__os_arm64x_dispatch_call`, `__os_arm64x_dispatch_call_no_redirect`. It emits metadata (`arm64ec_unmangled_name`, `arm64ec_ecmangled_name`, `arm64ec_exp_name`, `arm64ec_hasguestexit`) and the `llvm.arm64ec.symbolmap` global for later object emission/linking.
- **Risks:** several `FIXME`s and disabled `#if 0` paths mean argument-size/alignment-aware canonicalization is incomplete; variadic thunk lowering admits incomplete x64 handling; direct-call detection misses bitcasted callees; aggregate canonicalization is subtle and can miscompile unusual struct/array cases.
- **Study notes:** trace `processFunction` first, then compare entry/exit/guest-exit thunk construction. The hybrid patchable path is separate and alias-heavy; symbol renaming/comdat adjustments are core to understanding later Arm64EC asm emission.
