# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.h`
Declares the new-pass-manager entry point `HexagonVectorLoopCarriedReusePass` and documents the algorithm in far more detail than the implementation surface. The comments define the intended `DepChain` model, matching criteria, and PHI-based rewrite, so this header is the main study aid for understanding the `.cpp`; risk is documentation drift because the legacy pass and most mechanics live only in the implementation file.
