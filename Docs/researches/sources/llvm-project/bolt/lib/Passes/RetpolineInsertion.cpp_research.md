# Research: sources/llvm-project/bolt/lib/Passes/RetpolineInsertion.cpp

## Purpose

`RetpolineInsertion.cpp` implements an x86 BOLT pass that replaces indirect calls and branches with calls to generated retpoline thunks to mitigate branch target injection attacks.

## Important APIs/Data Structures

- `RetpolineInsertion::runOnFunctions()` scans functions and replaces indirect branches.
- `IndirectBranchInfo` classifies the original branch as call/tail-call/jump and register or memory addressed.
- `createRetpolineFunctionTag()` creates a unique thunk name per register or memory addressing pattern.
- `getOrCreateRetpoline()` deduplicates injected retpoline functions.
- `createNewRetpoline()` builds the three-block retpoline CFG.
- `createBranchReplacement()` emits the replacement load-to-r11 when needed and the direct call to the thunk.

## Control Flow

The pass exits unless `--insert-retpolines` is enabled, rejects non-x86 binaries, and requires relocations. It walks every instruction in every function and finds indirect calls or branches. For memory-indirect branches, it decides whether `%r11` is available based on PLT call annotations or `--r11-availability`.

If `%r11` is unavailable, the memory load happens inside the retpoline, so stack-pointer-relative addressing displacements are adjusted for the extra call/push stack effects. The pass then creates or reuses a matching retpoline thunk, replaces the indirect branch with a direct call to the thunk, and reports created thunk and transformed branch counts.

## Dependencies

The pass depends on x86-specific `MCPlusBuilder` helpers, `BinaryContext` injected-function creation, `MCInstPrinter` for register names, relocation mode, and command-line options `--insert-retpolines`, `--retpoline-lfence`, and `--r11-availability`.

## Integration Points

Generated retpolines are injected `BinaryFunction` objects in finalized CFG state. Rewritten branches become direct calls to those injected symbols, allowing normal BOLT emission and relocation handling. PLT-call annotations influence `%r11` availability.

## Risks

The pass is x86-only and exits otherwise. Memory operands using `%rsp` require displacement correction when the thunk loads the target after stack changes. `%r11` availability is a user-controlled contract; choosing an unsafe mode can clobber live state. The pass assumes relocation support and does not support non-relocation mode.

## Test/Build Signals

Useful signals include indirect register calls, indirect memory calls, indirect jumps and tail calls, PLT-call annotations, `%rsp` base/index memory operands, and all `--r11-availability` modes. Runtime output reports the number of created retpoline functions and retpolined branches.
