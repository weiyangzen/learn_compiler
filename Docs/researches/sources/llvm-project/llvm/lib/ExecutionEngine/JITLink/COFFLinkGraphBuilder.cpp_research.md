# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFLinkGraphBuilder.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFLinkGraphBuilder.cpp`
Implements generic COFF-to-`LinkGraph` lowering: section graphification, symbol graphification, directive handling, COMDAT handling, weak externals, alternate names, and inferred symbol sizes. Important methods are `buildGraph`, `graphifySections`, `graphifySymbols`, `handleDirectiveSection`, `flushWeakAliasRequests`, `handleAlternateNames`, `calculateImplicitSizeOfSymbols`, and the COMDAT helpers. Integration role: this is the central COFF object model translation layer used before arch-specific relocation attachment. Risks/study notes: many COFF features are only partially supported (`LARGEST` COMDAT, no validation for some selection types), `.voltbl` is skipped, symbol sizes are inferred heuristically from offsets, and correctness depends on strict COFF symbol-order conventions for COMDAT sequences.
