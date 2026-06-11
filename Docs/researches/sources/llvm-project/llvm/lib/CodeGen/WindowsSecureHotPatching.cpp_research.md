# Research: sources/llvm-project/llvm/lib/CodeGen/WindowsSecureHotPatching.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/WindowsSecureHotPatching.cpp`
- Purpose: marks selected functions for Windows Secure Hot-Patching and rewrites global-variable accesses inside marked functions through mutable `__ref_*` indirection globals so patched/unpatched code can share storage.
- Important symbols/config: module pass `WindowsSecureHotPatching`; CLI inputs `ms-secure-hotpatch-functions-file` and `ms-secure-hotpatch-functions-list`; core helpers are `globalVariableNeedsRedirect`, `getOrCreateRefVariable`, `searchConstantExprForGlobalVariables`, and `rewriteGlobalVariablesInConstant`.
- Dependencies/integration: runs in `doInitialization()` before CodeView hotpatch metadata collection; uses IRBuilder, debug info (`DIBuilder`), diagnostics, constant-expression lowering, and string/line-buffer utilities. The pass only rewrites functions with `marked_for_windows_hot_patching`.
- Risks/study notes: best-effort by design; constant-expression rewriting inserts instructions at entry, not near original use; pointer-containing constant globals are treated as needing redirect; several invariants are documented as unsupported, especially cases involving const globals that indirectly reference mutable globals.
