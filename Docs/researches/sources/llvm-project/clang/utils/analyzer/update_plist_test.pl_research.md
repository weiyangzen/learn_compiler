# Research: sources/llvm-project/clang/utils/analyzer/update_plist_test.pl

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/update_plist_test.pl`
Updates a test file by stripping existing `// CHECK` lines and regenerating them from an analyzer plist. Important logic skips the first plist `<array>` block and rewrites remaining indented XML as `CHECK`/`CHECK-NEXT`; it depends on Perl temp files and shell `cp`. Main risks are brittle plist-format assumptions and destructive in-place rewrite of the test file.
