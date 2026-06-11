# Research: sources/llvm-project/clang/utils/TableGen/ASTTableGen.h

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/TableGen/ASTTableGen.h`
Purpose: typed wrapper layer over raw TableGen records for AST nodes, properties, property types, creation/override rules, and hierarchy visitors.
Important symbols/configuration: macro constants encode `.td` field/class names; `WrappedRecord` centralizes safe access/comparison; wrapper classes like `ASTNode`, `PropertyType`, `Property`, `CreationRule`, and `OverrideRule` expose semantic getters.
Dependencies/integration: shared interface consumed by the AST/TableGen emitters to avoid stringly-typed record access everywhere.
Risks/study notes: many accessors assume schema correctness and will assert/fatal on bad input; this file effectively defines the TableGen schema contract for the AST property system.
