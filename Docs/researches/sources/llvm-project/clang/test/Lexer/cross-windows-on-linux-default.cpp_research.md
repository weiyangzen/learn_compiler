# Research: sources/llvm-project/clang/test/Lexer/cross-windows-on-linux-default.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cross-windows-on-linux-default.cpp`
Purpose: checks that under `-fms-extensions` a Windows-style backslash include is accepted even on non-Windows hosts. Important symbols/config: `#include "Inputs\success.h"` should reach the sentinel `#error success`. Dependencies/integration: contrasts with the next file, which omits `-fms-extensions`. Risks/study notes: host path handling and language-extension flags intentionally affect include spelling semantics.
