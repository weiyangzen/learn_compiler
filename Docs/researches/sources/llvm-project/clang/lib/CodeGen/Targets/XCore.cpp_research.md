# Research: sources/llvm-project/clang/lib/CodeGen/Targets/XCore.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/XCore.cpp`
- Purpose: provides XCore varargs lowering and emits XCore-specific linker metadata describing C-visible symbol types as “TypeStrings”.
- Important symbols: `TypeStringCache` prevents infinite recursion while encoding recursive record types and distinguishes `NonRecursive`, `Recursive`, `Incomplete`, `IncompleteUsed`; `appendType()` and its helpers encode builtins, qualifiers, pointers, arrays, functions, enums, and records; `XCoreTargetCodeGenInfo::emitTargetMetadata()` attaches `xcore.typestrings` named metadata.
- Dependencies: `DefaultABIInfo`, `CodeGenModule`, many Clang AST type nodes, LLVM YAML/string utilities, `ASTRecordLayout`, metadata APIs.
- Integration role: beyond normal ABI lowering, XCore emits ABI/tooling metadata for globals and functions with C linkage so the linker can validate type safety properties.
- Risks: type-string generation is intentionally conservative; unsupported builtins or type forms return `false`, which suppresses metadata emission. Recursive caching is subtle and stateful; incorrect cache transitions would yield malformed or prematurely expanded recursive encodings.
- Study notes: the comments above `TypeStringCache` are the design spec. `appendRecordType()` and `appendEnumType()` show the exact ordering rules: unions and enums are sorted; structs preserve declaration order.
