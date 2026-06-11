# Research: sources/llvm-project/clang/test/TableGen/select-enum-errors.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/select-enum-errors.td`
Purpose: negative coverage for `%enum_select` parser rules in diagnostic text. It tests duplicate enum names, duplicate enumerators, and malformed modifiers under `ERROR1`..`ERROR4`. Integration role is backend parser hardening for enum-style substitutions.
