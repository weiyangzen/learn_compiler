# Research: sources/llvm-project/clang/test/CIR/CodeGen/default-func-attrs-cmd-line.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/default-func-attrs-cmd-line.cpp`
Tests propagation of `-default-function-attr` CLI options into both CIR function definitions and callsites, and into emitted LLVM attributes. Important configuration is mixed bare and key/value attrs (`just_key`, `key=value`, `key-2=1`); risk is mostly attr parsing, quoting, or ordering drift.
