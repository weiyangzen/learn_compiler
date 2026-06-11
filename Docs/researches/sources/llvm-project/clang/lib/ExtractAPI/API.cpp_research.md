# Research: sources/llvm-project/clang/lib/ExtractAPI/API.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/API.cpp`
Provides core ExtractAPI record infrastructure: `SymbolReference`, `APIRecord`/`RecordContext` casting helpers via `APIRecords.inc`, intrusive child-chain management, `APISet` USR lookup/copy-once string storage, and record removal/reparenting. Dependencies are LLVM allocators/containers and the generated record-kind tables; integration role is to hold the extracted symbol graph before serialization. Risks/study notes: chain integrity relies on the `First`/`Last` invariant and manual `NextInContext` maintenance, and `removeRecord` has nontrivial behavior because children may be promoted into a parent context or top-level list.
