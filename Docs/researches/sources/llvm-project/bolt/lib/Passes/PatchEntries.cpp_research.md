# Research: sources/llvm-project/bolt/lib/Passes/PatchEntries.cpp

## Purpose

`PatchEntries.cpp` implements `PatchEntries::runOnFunctions()`, the BOLT pass that overwrites original function entry points with long tail calls into emitted optimized code. This keeps execution from re-entering stale original bodies when BOLT cannot duplicate all associated metadata, such as unwind ranges, debug info, exception metadata, or jump-table references.

## Important APIs/Data Structures

- `PatchEntries::runOnFunctions(BinaryContext &BC)` is the only pass entry point in this file.
- `Patch` records the entry symbol and original address to patch.
- `BinaryFunction::forEachEntryPoint()` enumerates all entry offsets and symbols that must be patched atomically per function.
- `MCPlusBuilder::createLongTailCall()` builds the patch sequence and is also used to derive the fixed `PatchSize`.
- `BinaryContext::createInstructionPatch()` creates the synthetic patch function at the original address.
- `NameResolver::append(..., ".org.0")` names patch functions for original-entry redirection.

## Control Flow

The pass first decides whether any function needs patching, unless patching was forced. A function needs patching if it explicitly requests it or if BOLT will not emit it and it lacks external reference relocations. If no such function exists, the pass exits early.

For each emitted function, the pass skips small or metadata-simple cases unless force patching, EH ranges, or explicit patch requests require action. It computes all pending entry patches first, rejecting the whole function if patches would overlap or extend past `getMaxSize()`. On success, each original entry gets a long tail call to the emitted function symbol, with a BTI fixup applied when the binary uses BTI. On failure, the function is marked ignored so BOLT will not optimize it unsafely.

## Dependencies

This pass depends on `BinaryContext`, `BinaryFunction`, target-specific `MCPlusBuilder` patch generation, BOLT command-line options such as `ForcePatch` and `Verbosity`, and the name resolver. It also depends on emitted-size calculation to assert that a generated patch still fits within the precomputed patch envelope.

## Integration Points

The pass integrates with BOLT's emission policy through `BC.shouldEmit()`, function ignore state through `Function.setIgnored()`, and instruction patching through `BC.createInstructionPatch()`. It is related to external-reference scanning because successful external reference discovery can remove the need to patch original code.

## Risks

The main risk is partial patchability: if any entry point in a function cannot be patched, all pending patches for that function must be abandoned. Patch-size calculation must remain consistent with target code generation. BTI-aware binaries require symbol fixups on the generated branch target path. Incorrectly skipping a function could leave a stale original entry executable.

## Test/Build Signals

Useful signals include BOLT runs with `--force-patch`, functions with multiple entry points, tiny functions below the patch size, EH-range functions, folded functions, and BTI-enabled targets. Logs include `BOLT-INFO: patching entries in original code` and warnings for functions that cannot be patched and are marked unoptimized.
