# Research: sources/llvm-project/clang/lib/Index/IndexingContext.h

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Index/IndexingContext.h`
- Purpose: declares `IndexingContext`, the shared mutable state and public API for Clang’s indexing walks.
- Important symbols/configuration: exposes option queries (`shouldIndexFunctionLocalSymbols`, `shouldIndexImplicitInstantiation`, `shouldIndexTemplateParameters`), event emission (`handleDecl`, `handleReference`, macro handlers, `importedModule`), and traversal helpers (`indexTagDecl`, `indexTypeSourceInfo`, `indexTypeLoc`, `indexNestedNameSpecifierLoc`, `indexDeclContext`, `indexBody`, `indexTopLevelDecl`, `indexDeclGroupRef`).
- Dependencies: public indexing APIs (`IndexSymbol.h`, `IndexingAction.h`), macro/identifier types, forward declarations for AST and semantic classes, and `HeuristicResolver` ownership via `unique_ptr`.
- Integration role: this header defines the contract shared by the indexing implementation files in `clang/lib/Index`.
- Risks/study notes: destructor is intentionally out-of-line to hide `HeuristicResolver` completeness requirements. The interface mixes low-level occurrence emission and high-level traversal entry points, so call ordering matters for correct parent/context propagation.
