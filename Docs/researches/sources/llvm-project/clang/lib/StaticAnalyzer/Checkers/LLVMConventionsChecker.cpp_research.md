# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/LLVMConventionsChecker.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/LLVMConventionsChecker.cpp`
- Purpose: defines `LLVMConventionsChecker`, a mostly syntactic AST-based checker enforcing LLVM/Clang-specific conventions: `StringRef` lifetime safety and “AST nodes must not own heap-allocating fields”.
- Important symbols: `IsLLVMStringRef`, `IsStdString`, `IsStdVector`, `IsSmallVector`, `IsPartOfAST`; `StringRefCheckerVisitor` pattern-matches a specific initializer chain that binds `StringRef` to a temporary `std::string`; `ASTFieldVisitor` recursively walks field graphs and reports `std::vector`, `std::string`, or `llvm::SmallVector` storage inside Clang AST classes.
- Dependencies: Clang AST type APIs (`QualType`, `RecordDecl`, `TemplateSpecializationType`, `StmtVisitor`), Static Analyzer reporting APIs (`BugReporter`, `Checker`), and LLVM string/stream helpers (`SmallString`, `raw_svector_ostream`).
- Integration role: hooks `check::ASTDecl<CXXRecordDecl>` for class-layout inspection and `check::ASTCodeBody` for function-body scanning; registered through `registerLLVMConventionsChecker`.
- Risks: the `StringRef` check is a brittle shape match over exact AST node nesting and may miss equivalent lifetime bugs with slightly different construction patterns; `ASTFieldVisitor` recursively descends record fields without visible cycle protection, so correctness depends on benign AST field graphs; duplicate reports across translation units are explicitly acknowledged.
- Study notes: `InNamespace` intentionally only matches top-level namespaces; “part of AST” is inferred via inheritance from `clang::Stmt`, `clang::Type`, `clang::Decl`, or `clang::Attr`, so the heap-allocation rule propagates through subclass hierarchies.
