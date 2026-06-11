# Research: sources/llvm-project/clang/test/Driver/fsanitize-safe-stack.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-safe-stack.c`
Tests enabling SafeStack, forbidding coexistence with ASan, and coexistence with stack protector options on supported Linux/Android targets. The main integration point is that SafeStack should not accidentally suppress or require stack-protector emission beyond the explicit options.
