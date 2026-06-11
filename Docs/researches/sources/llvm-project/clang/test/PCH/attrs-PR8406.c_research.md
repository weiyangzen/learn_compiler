# Research: sources/llvm-project/clang/test/PCH/attrs-PR8406.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/attrs-PR8406.c`
Purpose: regression ensuring aligned field attributes survive PCH into LLVM IR. Important symbol is `struct Bar { int buffer[123] __attribute__((__aligned__(512))); }`, with `foo()` just forcing use. Dependencies/integration: attribute serialization and CodeGen layout/alignment emission. Risk/study note: alignment affects ABI/data layout, so silent loss would be serious.
