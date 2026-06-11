# Research: sources/llvm-project/clang/test/Preprocessor/sanitizer-predefines.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/sanitizer-predefines.c`
Purpose: verifies sanitizer predefines on AArch64 Linux. It checks `__SANITIZE_ADDRESS__`, `__SANITIZE_HWADDRESS__`, and `__SANITIZE_THREAD__` for address/kernel-address, hwaddress/kernel-hwaddress, and thread sanitizers. Dependency is on `-fsanitize=` mode selection through `%clang_cc1`. Study note: this is intentionally narrow and only covers preprocessor exposure, not instrumentation.
