# Research: sources/llvm-project/llvm/lib/LTO/UpdateCompilerUsed.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/LTO/UpdateCompilerUsed.cpp`
Purpose: preserves user-supplied libcalls and asm-referenced globals by appending them to `llvm.compiler.used`, preventing later optimization/internalization from deleting them.

Important symbols/configuration:
- `PreserveLibCallsAndAsmUsed` scans functions, globals, and aliases.
- `initializeLibCalls` collects runtime library names from both `TargetLibraryInfo` and per-subtarget `TargetLowering` libcalls.
- `findLibCallsAndAsm` preserves non-declaration, non-private globals if they match known libcall names or mangled names present in `AsmUndefinedRefs`.
- Public entrypoint is `llvm::updateCompilerUsed`.

Dependencies:
- Uses `TargetMachine`, `TargetSubtargetInfo`, `TargetLowering`, `TargetLibraryInfo`, `Mangler`, and `appendToCompilerUsed`.

Integration role:
- This is an LTO utility invoked before aggressive IPO passes so link-time transforms do not drop definitions that later lowering or inline asm may require.

Risks:
- Matching is name-based; if runtime expectations or asm naming are wrong, preservation can be incomplete or over-conservative.
- Declarations/private linkage are skipped entirely, which is correct for current intent but important when debugging “missing symbol” issues.

Study notes:
- The libcall set comes from both generic C runtime knowledge and target-specific lowering hooks; both matter.
- Alias handling is explicit only for function aliases when checking libcall preservation.
