# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.yaml

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.yaml`
Purpose: text-form Mach-O fixture for `Simple.framework` used by InstallAPI tests. Important content: full load-command graph, Objective-C metadata sections, export trie, bind/rebase opcodes, symbol/string tables, and function starts covering classes like `Simple`, `Base`, `FooClass`, protocols, ivars, globals, weak globals, and categories. Dependencies/integration: links against Foundation, CoreData, `libobjc`, and `libSystem`, so it exercises framework surface extraction from real-ish binary metadata rather than headers alone. Risks/study: this is ABI-sensitive fixture data; small section/order/name changes can invalidate expectations, so study `ExportTrie`, `StringTable`, and ObjC class/category/protocol records together.
