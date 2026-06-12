# Research: sources/llvm-project/bolt/include/bolt/Passes/AllocCombiner.h

## Purpose
`AllocCombiner.h` declares a pass that combines stack allocation or stack adjustment sequences in binary functions. The goal is to reduce redundant frame adjustments and improve generated code after other transformations.

## Important APIs and Data Structures
`AllocCombinerPass` derives from `BinaryFunctionPass`. It tracks `NumCombined`, `DynamicCountCombined`, and `FuncsChanged`. The private `combineAdjustments` helper performs per-function transformation. Public methods include `getName`, `shouldPrint`, and `runOnFunctions`.

## Control Flow
`runOnFunctions` scans eligible functions and calls `combineAdjustments`. Modified functions are recorded in `FuncsChanged`, which gates printing through `shouldPrint`. Static and dynamic counters summarize how many adjustments were combined and how often they execute.

## Dependencies
The header depends on `BinaryPasses.h` for pass infrastructure, binary function declarations, LLVM command-line options, and dense sets through included headers.

## Integration Points
The pass relies on target stack-adjustment recognition and rewriting from `MCPlusBuilder`. It interacts with frame optimization, CFI correctness, and finalization passes that must see consistent stack state after transformations.

## Risks
Combining stack adjustments can break unwinding, exception handling, or stack access offsets if CFI and frame references are not updated consistently. The include guard name mentions `FRAMEDEFRAG`, which is harmless but confusing. Dynamic counts must correspond to transformed instructions to avoid misleading reports.

## Test and Build Signals
Signals include stack-frame optimization tests, CFI/unwind tests, and pass printing for changed functions. Runtime failures may show up as bad backtraces, crashes in exception paths, or incorrect stack accesses.
