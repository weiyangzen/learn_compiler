# Research: sources/llvm-project/lld/COFF/ICF.h

## Purpose
`ICF.h` declares the public entry point for COFF Identical Code Folding.

## Important APIs and Data Structures
The header forward-declares `COFFLinkerContext` and declares `void doICF(COFFLinkerContext &ctx);`. No data structures are defined here; implementation details are private to `ICF.cpp`.

## Control Flow
Consumers include this header when they need to run the ICF pass. The actual control flow starts in `doICF`, which constructs the internal implementation object and calls its `run` method.

## Dependencies
The header only depends on the namespace declaration and a forward declaration, so it avoids pulling in chunk or symbol definitions.

## Integration Points
This is the compile-time boundary between the COFF driver/link pipeline and the ICF implementation. It lets higher-level code trigger folding without depending on the internal equivalence-class algorithm.

## Risks
The signature assumes all ICF inputs and outputs are reachable through `COFFLinkerContext`. Any future need for separate pass configuration would require expanding this interface or the context.

## Test and Build Signals
Build breakage would usually be caused by namespace or signature mismatches with callers. Behavioral tests live with `ICF.cpp` because this header only exposes the entry point.

