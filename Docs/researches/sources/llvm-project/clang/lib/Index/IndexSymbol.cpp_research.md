# Research: sources/llvm-project/clang/lib/Index/IndexSymbol.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Index/IndexSymbol.cpp`
- Purpose: maps Clang AST declarations and macros to `index::SymbolInfo`, symbol roles, printable names, and string forms used by the indexing subsystem.
- Important symbols/configuration: `isFunctionLocalSymbol`, `getSymbolInfo`, `getSymbolInfoForMacro`, `applyForEachSymbolRoleInterruptible`, `printSymbolRoles`, `printSymbolName`, and the `get*String` helpers for `SymbolKind`, `SymbolSubKind`, and `SymbolLanguage`. Special cases include Objective-C unit tests (`XCTestCase` / `test*`), Interface Builder attributes, GameKit inspectable annotations, template specialization flags, and Swift via `ExternalSourceSymbolAttr`.
- Dependencies: heavy use of Clang AST node classes (`Decl`, `TagDecl`, `FunctionDecl`, ObjC/C++ decl kinds, template decls), `MacroInfo`, and the public indexing enums from `clang/Index/IndexSymbol.h`.
- Integration role: this is the central classification layer that turns raw AST/macros into stable indexing metadata consumed by higher-level index traversal and downstream index clients.
- Risks/study notes: classification is a large hand-maintained switch over `Decl::Kind`, so new AST kinds or changed semantics can silently fall back to `Unknown` or hit `llvm_unreachable`. Some heuristics are intentionally policy-laden rather than semantic truth, such as XCTest detection by superclass/name pattern and forcing generic symbols to `CXX`.
