# Research: sources/llvm-project/clang/test/AST/ast-dump-records-json.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-records-json.cpp`
- Purpose: regression test for `-ast-dump=json` on record-like declarations in C++17, covering forward declarations, complete definitions, bit-fields, anonymous structs/unions, arrays/flexible arrays, unions, and inheritance metadata.
- Important symbols/config: `A/C/D/E/G`, `Base1..Base3`, `Derived1..Derived6`; `RUN` uses `%clang_cc1 -ast-dump=json`; checks are auto-generated (`gen_ast_dump_json_test.py`) and validate JSON keys like `definitionData`, `bases`, `inner`, `previousDecl`, `isBitfield`, `IndirectFieldDecl`, `writtenAccess`, `isVirtual`, `isPackExpansion`.
- Dependencies: Clang cc1 JSON AST dumper, `FileCheck`, C++17 parsing, builtin injected records (`__NSConstantString_tag`, `__va_list_tag`).
- Integration role: pins the JSON schema and emitted semantic flags for `CXXRecordDecl` nodes, especially implicit child nodes and record property computation.
- Risks: highly brittle to formatting/schema drift and source offset changes; even harmless AST JSON field reordering, added properties, or builtin-record behavior can break the test.
- Study notes: compare `struct C`/`union G` for anonymous-member lowering; `Derived3/4/5/6` show how virtual/access/pack-expansion bases surface in JSON; `Base*` sections also show implicit special members appearing in `inner`.
