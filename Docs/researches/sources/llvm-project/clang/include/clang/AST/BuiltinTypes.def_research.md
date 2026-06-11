# Research: sources/llvm-project/clang/include/clang/AST/BuiltinTypes.def

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/BuiltinTypes.def`
Purpose: TableGen-style macro database enumerating Clang builtin types, their categories, and ASTContext singleton storage identities. It distinguishes signed/unsigned/floating/placeholder/shared-singleton cases and encodes ordering constraints such as “`Overload` should be the first placeholder type”. Integration role: this file is included under different macro definitions to generate enums, singleton members, and classification logic. Risks/study notes: this is declarative source, but ordering and shared-singleton choices are semantic; changing category or position can break assumptions in type classification code.
