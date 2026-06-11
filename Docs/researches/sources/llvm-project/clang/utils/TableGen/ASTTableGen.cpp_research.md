# Research: sources/llvm-project/clang/utils/TableGen/ASTTableGen.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/TableGen/ASTTableGen.cpp`
Purpose: helper implementation for Clang AST-related TableGen wrappers and hierarchy traversal.
Important symbols: `HasProperties::getName`, `DeclNode::getClassName/getId`, `TypeNode::getClassName/getId`, `StmtNode::getClassName/getId`, `PropertyType::emitCXXValueTypeName`, and `visitASTNodeHierarchyImpl`.
Dependencies/integration: built into `clang-tblgen`; sits on top of LLVM TableGen `Record`/`RecordKeeper` APIs and underpins multiple emitters.
Risks/study notes: node naming rules are intentionally irregular across Decl/Type/Stmt; generic property type handling aborts on unexpected cases instead of reporting structured errors.
