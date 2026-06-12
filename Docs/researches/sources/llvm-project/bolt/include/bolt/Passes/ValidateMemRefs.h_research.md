# Research: sources/llvm-project/bolt/include/bolt/Passes/ValidateMemRefs.h

## Purpose
Declares a post-processing pass that detects memory references causing ambiguous data-section symbols and currently focuses on false references to jump-table locations.

## Important APIs/Data Structures
`ValidateMemRefs` derives from `BinaryFunctionPass`, declares `checkAndFixJTReference()`, per-function `runOnFunction()`, and static atomic counter `ReplacedReferences`.

## Control Flow
`runOnFunctions()` scans functions and instructions. When a memory operand references a symbol/offset that looks like a false jump-table reference, `checkAndFixJTReference()` repairs or disambiguates it and updates the counter.

## Dependencies
Depends on `BinaryPasses.h`, jump-table symbols, data-section symbol resolution, instruction operand inspection, and atomic statistics.

## Integration Points
Protects data movement and jump-table handling by removing ambiguous references before passes such as data reordering or emission rely on symbol identity.

## Risks
Over-fixing can alter legitimate data references, while under-fixing leaves symbols unmoveable or ambiguous. The pass is currently scoped narrowly to jump-table false references.

## Test/Build Signals
Signals include `ReplacedReferences` increments on known false jump-table references, no ambiguous symbol warnings downstream, and unchanged real memory references.
