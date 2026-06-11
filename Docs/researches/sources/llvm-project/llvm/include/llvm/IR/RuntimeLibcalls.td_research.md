# Research: sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcalls.td

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcalls.td`
- Master TableGen inventory for LLVM runtime libcalls. It declares abstract `RuntimeLibcall` IDs for integer/FP/conversion/memory/exception/atomic/ObjC/vector-math operations, then binds them to concrete symbol names via `RuntimeLibcallImpl`, grouped into target/ABI-specific `SystemRuntimeLibrary` sets such as `AArch64SystemLibrary`, `ARMSystemLibrary`, `X86_32SystemLibrary`, `PPCSystemLibrary`, `WasmSystemLibrary`, and vector-library maps like `LIBMVEC_*`, `SVML_VECFUNCS`, `SLEEFGNUABI_*`, `ARMPL_VECFUNCS`, `AMDLIBM_VECFUNCS`.
- Key configuration is predicate-driven: `RuntimeLibcallPredicate` instances model OS/ABI/exception-model conditions, and higher-level `defvar` sets such as `DefaultRuntimeLibcallImpls`, `WinDefaultLibcallImpls`, `DefaultStackProtector`, `DarwinExp10`, `ExceptionModelCalls` compose the final availability. Main risks are brittleness from positional/string-based naming, large cross-target override sets, and acknowledged FIXME areas around default-set subtraction and conflicting F80/F128/PPCF128 behavior; study this as generated ABI policy, not executable logic.
