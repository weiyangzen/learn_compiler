# Research: sources/llvm-project/clang/test/Driver/fsanitize-use-after-return.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-use-after-return.c`
Tests ASan’s `-fsanitize-address-use-after-return=` policy flag, confirming no default emission, valid values `never|runtime|always`, last-option-wins precedence, and invalid-value rejection. It is a focused driver parser/forwarding test for a runtime instrumentation policy knob.
