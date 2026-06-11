# Research: sources/llvm-project/clang/test/AST/ast-dump-attr-json.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-attr-json.cpp`
Purpose: comprehensive JSON-dump coverage for declaration attributes on variables. The file exercises `alias`, `cleanup`, `deprecated`, `unavailable`, `section`, `visibility`, `tls_model`, and `availability`, including pragma-applied attributes; integration is JSON serialization of attribute payloads and source ranges. Risk is very high brittleness because checks pin offsets, ranges, field names, and attribute-specific JSON keys.
