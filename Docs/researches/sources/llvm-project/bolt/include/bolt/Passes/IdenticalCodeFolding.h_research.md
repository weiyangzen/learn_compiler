# Research: sources/llvm-project/bolt/include/bolt/Passes/IdenticalCodeFolding.h

## Purpose
Declares BOLT's identical code folding optimization, which redirects references from equivalent functions to a single representative when safe. It includes safety screening for function references that cannot be folded.

## Important APIs/Data Structures
`IdenticalCodeFolding` derives from `BinaryFunctionPass` and defines `ICFLevel` modes `None`, `Safe`, and `All`. It stores a sparse bit vector of vtable address granularity units and helpers to mark/query vtable addresses. `DeprecatedICFNumericOptionParser` handles legacy numeric option forms.

## Control Flow
`runOnFunctions()` scans symbols and relocations, marks functions unsafe to fold, analyzes disassembled functions for non-control-flow uses, and then folds eligible identical functions according to the configured level.

## Dependencies
Depends on `BinaryFunction`, `BinaryPasses.h`, LLVM `SparseBitVector`, command-line parsing, symbol tables, relocations, and instruction reference classification.

## Integration Points
Interacts with relocation rewriting, symbol resolution, vtable detection, and function body comparison. It must run in a phase where references can still be updated consistently.

## Risks
Aggressive folding can break code that relies on function address identity, vtable contents, or data relocations. The vtable granularity filter reduces false unsafe markings but can also miss unusual metadata references.

## Test/Build Signals
Signals include folded-function counts, warnings for deprecated numeric options, preserved vtable-dispatched behavior, and no folding of functions referenced from unsafe data or non-control-flow instructions in safe mode.
