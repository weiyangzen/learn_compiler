# Research: sources/llvm-project/llvm/lib/Support/BuryPointer.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BuryPointer.cpp`
- Purpose: intentionally leaks a small bounded number of pointers to suppress destructor/leak-detector issues for shutdown-only objects.
- Important symbols/config: `BuryPointer`, fixed `kGraveYardMaxSize = 16`, static `GraveYard` and atomic `GraveYardSize`.
- Dependencies: `LLVM_ATTRIBUTE_USED`, `std::atomic`.
- Integration role: utility for “burying” pointers that should survive until process exit.
- Risks: after 16 calls, new pointers are not retained, intentionally allowing leak detectors to report unexpected repeated use. No memory ordering beyond atomic increment is needed because exact ordering is irrelevant.
- Study notes: this is a deliberate leak-control mechanism, not a general ownership tool.
