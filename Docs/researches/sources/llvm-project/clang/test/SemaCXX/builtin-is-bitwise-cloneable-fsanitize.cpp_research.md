# Research: sources/llvm-project/clang/test/SemaCXX/builtin-is-bitwise-cloneable-fsanitize.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-is-bitwise-cloneable-fsanitize.cpp`
Purpose: checks `__is_bitwise_cloneable` under normal layout and ASan field-padding layout. Important symbols: `S`, `U`, `Derived`, `SANITIZER_ENABLED`. Dependencies/config: one run with `-fsanitize=address -fsanitize-address-field-padding=1`, one without, both on `x86_64-unknown-linux`. Integration role: ties trait results to ABI/layout details, especially sanitizer-added poisoned padding. Risks/study notes: `sizeof` assertions hard-code current sanitizer layout behavior.
