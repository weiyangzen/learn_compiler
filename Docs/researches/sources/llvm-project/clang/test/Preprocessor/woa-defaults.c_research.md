# Research: sources/llvm-project/clang/test/Preprocessor/woa-defaults.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/woa-defaults.c`
Purpose: validates default predefined macros for Windows on ARM (`armv7-windows`). It checks Microsoft-style macros (`_M_ARM`, `_M_THUMB`, `_M_ARM_FP`, `_WIN32`), ABI/layout macros (`__ARM_PCS`, `__SIZEOF_*`, pointer types), absence of unrelated macros, and `_CHAR_UNSIGNED` only under `-fno-signed-char`. Integration role is target-default ABI and compatibility surface for WoA. Risk is mismatch between frontend defaults and MSVC-compatible expectations.
