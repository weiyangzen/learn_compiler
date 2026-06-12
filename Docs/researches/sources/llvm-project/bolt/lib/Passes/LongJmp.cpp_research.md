# Research: sources/llvm-project/bolt/lib/Passes/LongJmp.cpp

## Purpose

`LongJmp.cpp` implements BOLT's long-branch relaxation pass. It ensures direct branches and calls remain within target-specific PC-relative encoding ranges after layout changes. In compact code model mode it relaxes local branches with trampolines inside function fragments; otherwise, on AArch64, it performs iterative tentative layout, stub insertion, stub sharing, and stub relaxation.

## Important APIs/Data Structures

Top-level helpers include `relaxStubToShortJmp`, `relaxStubToLongJmp`, `getBBAtHotColdSplitPoint`, and `mayNeedStub`. Core methods include `createNewStub`, `lookupStubFromGroup`, `lookupGlobalStub`, `lookupLocalStub`, `replaceTargetWithStub`, `updateStubGroups`, `tentativeBBLayout`, `tentativeLayoutRelocColdPart`, `tentativeLayoutRelocMode`, `tentativeLayout`, `usesStub`, `getSymbolAddress`, `relaxStub`, `needsStub`, `relax`, `relaxLocalBranches`, and `runOnFunctions`.

The pass maintains hot/cold function addresses, basic-block addresses, local and global stub groups, per-function stub sets, shared-stub bookkeeping, stub encoding widths, and hot/cold stub counters. `GroupStubs` controls sharing stubs across functions.

## Control Flow

`runOnFunctions` first asserts that the selected split strategy is compatible. If `CompactCodeModel` is active, it prints a branch-relaxation message and runs `relaxLocalBranches` in parallel on simple emitted functions.

`relaxLocalBranches` handles per-function compact-model relaxation. It skips small unsplit functions, computes output offsets per fragment, splits unconditional branches into trampoline blocks, repeatedly scans branch instructions whose encodings have limited span, and relaxes out-of-range edges by reusing a trampoline, adding a cold end-of-fragment trampoline, reversing a conditional branch when possible, or inserting new taken/fallthrough trampolines. It then inserts all trampoline blocks into the function layout.

Outside compact mode, `runOnFunctions` gets output functions and iterates until no modifications occur. Each iteration computes tentative hot/cold layout addresses, updates stub-group addresses, calls `relax` for each function, and fixes branches for simple modified functions. `relax` scans non-stub instructions, tests range with `needsStub`, chooses an insertion point near the source or hot/cold frontier, rewrites the instruction through `replaceTargetWithStub`, relaxes stubs to short or long jumps if needed, and inserts new stub blocks.

## Dependencies

This file includes `LongJmp.h`, `ParallelUtilities.h`, `CommandLineOpts.h`, and `MathExtras.h`. It uses many global layout options, including text/function alignment, old text reuse, hot-functions-at-end, compact code model, split strategy, and hugify behavior. It depends on target-specific `MCPlusBuilder` APIs for branch classification, PC-relative encoding size, short/long jump creation, target replacement, BTI fixups, and branch-condition reversal.

## Integration Points

The pass integrates with BOLT's final layout planning, hot/cold splitting, function fragments, branch fixing, CFG successor counts, entry points for call stubs, and BTI handling. Stub blocks are normal `BinaryBasicBlock`s inserted into `BinaryFunction` layouts and tracked so later scans avoid treating them like original code. Shared function-call stubs can be reused across functions when grouping is enabled.

## Risks

Branch relaxation is sensitive to exact size estimates and alignment. Tentative layout must match final emission closely enough that range decisions remain valid. Non-simple functions cannot tolerate arbitrary layout changes, so the pass inserts stubs at constrained locations. AArch64 PIC binaries cannot always use absolute long jumps; `relaxStub` reports a fatal error when a required long jump is impossible. Compact-mode trampoline insertion must preserve branch counts, fallthrough semantics, fragment numbering, and offset updates across multiple iterations.

## Test/Build Signals

Expected info output includes compact-model relaxation start or full stub-insertion start, followed by counts for hot stubs, cold stubs, shared uses, and iterations. Tests should cover compact local relaxation, conditional-branch reversal, non-reversible fallthrough trampolines, cold zero-count end trampolines, hot/cold split frontier insertion, local and global stub reuse, stub relaxation from single-instruction to short/long forms, AArch64 PIC fatal path for unreachable long jumps, and branch fixing after modification.

