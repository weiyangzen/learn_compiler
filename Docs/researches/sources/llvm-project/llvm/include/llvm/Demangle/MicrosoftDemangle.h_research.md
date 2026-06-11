# Research: sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangle.h

Source group: `group-006189-3d9d132520a2`
Grouped report: `Docs/researches/groups/group-006189-3d9d132520a2_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangle.h`
- Purpose: public/parser-facing header for LLVM’s MSVC demangler. It declares the arena allocator, back-reference state, parse modes, and the `Demangler` class with its recursive-descent entry points.
- Important symbols/configuration: `ArenaAllocator` is the bump-style storage with no destructor calls for contained objects; `BackrefContext` stores the ABI-limited back-reference tables for names and function parameters; `QualifierMangleMode`, `NameBackrefBehavior`, and `FunctionIdentifierCodeGroup` guide parsing decisions; `Demangler::parse` and `parseTagUniqueName` are the public entry points; `Error`, `Arena`, and `Backrefs` hold parser state.
- Dependencies: includes `Demangle.h`, `DemangleConfig.h`, and `MicrosoftDemangleNodes.h`. It also depends on `std::string_view` and `std::optional`-style APIs in signatures, so it is tightly coupled to the node definitions and external demangle entry points.
- Integration role: this is the MSVC-side counterpart to the Itanium parser, building a `SymbolNode` tree that is later rendered through node `output()` methods using the shared `OutputBuffer` abstraction.
- Risks: the allocator’s “no dtors” rule means node types must stay simple and allocator-compatible; parsing consumes the input `std::string_view` in place, so callers must treat it as mutable state; back-reference storage is small and ABI-shaped, so logic around `NamesCount` and `FunctionParamCount` is sensitive.
- Study notes: the most important control points are `demangleEncodedSymbol`, `demangleType`, `demangleFunctionEncoding`, and the backref helpers. Compare this header with `MicrosoftDemangleNodes.h` to map parser routines to produced node shapes.
