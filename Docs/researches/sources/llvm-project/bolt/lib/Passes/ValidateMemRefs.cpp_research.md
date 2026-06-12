# Research: sources/llvm-project/bolt/lib/Passes/ValidateMemRefs.cpp

## Purpose
This file implements `ValidateMemRefs`, a pass that validates symbol references in instructions against BOLT jump-table ownership. Its main repair is rewriting references to another function's jump table so they become ordinary read-only data references rather than illegal jump-table accesses.

## Important APIs and Data Structures
The key methods are `runOnFunctions`, `runOnFunction`, and `checkAndFixJTReference`. The pass uses `BinaryContext` symbol and binary-data lookup, `JumpTable` parent metadata, `MCPlusBuilder::getTargetSymbolInfo`, and `setOperandToSymbolRef`. `ReplacedReferences` is a static atomic counter used for reporting cross-function jump-table reference rewrites.

## Control Flow
`runOnFunctions` only runs on X86 and only when jump-table support is beyond `JTS_NONE` and `JTS_BASIC`. It dispatches functions through `ParallelUtilities::runOnEachFunctionWithUniqueAllocId`, skipping functions without CFG and forcing sequential execution.

`runOnFunction` scans all prime expression operands in every instruction. For each target symbol, it calls `checkAndFixJTReference`. That helper resolves the symbol to `BinaryData`, finds the containing jump table, checks whether the current function is a legitimate parent, and if not, creates or reuses a global `DATAat` symbol one byte before the jump-table label. It rewrites the operand to that symbol with offset adjusted by one, then increments the replacement counter.

## Dependencies
The file depends on `ValidateMemRefs.h`, `ParallelUtilities`, BOLT jump-table and binary-data metadata, and target instruction operand helpers.

## Integration Points
This pass runs after jump tables have been identified and before transformations or emission rely on jump-table ownership. It integrates with `BinaryContext`'s global symbol table and jump-table registry and reports the number of object references rewritten.

## Risks
The one-byte-before-symbol rewrite is a convention that depends on surrounding data-symbol handling. If the previous byte is not representable or collides with another special symbol, diagnostics may be hard to interpret. The pass is X86-only and only handles expression operands with resolvable target symbols. Forced sequential execution avoids locking surprises, but the helper still takes a context lock for binary-data lookup and symbol mutation.

## Test and Build Signals
Runtime signal is `BOLT-INFO: validate-mem-refs updated ... object references` when repairs occur. Tests should cover legitimate same-function jump-table references, cross-function jump-table references rewritten to `DATAat + 1`, non-jump-table symbols left unchanged, missing binary-data symbols, skipped jump-table modes, and X86-only behavior.
