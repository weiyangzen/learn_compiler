# Research: sources/llvm-project/clang/test/Sema/attr-availability-anyappleos-ast.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-anyappleos-ast.c`
Purpose: AST-dump test ensuring an explicit `anyAppleOS` availability attribute is preserved while Clang also synthesizes an implicit platform-specific child attr for Apple triples only. Important symbols are `func1`..`func5` and the per-platform `FileCheck` prefixes. Dependencies are AST dumping and platform remapping logic for iOS/macOS/tvOS/watchOS/xros/macCatalyst. Integration role: defines internal representation, not just diagnostics, for a new umbrella availability spelling. Risks/study notes: Linux is expected to show no availability attr at all.
