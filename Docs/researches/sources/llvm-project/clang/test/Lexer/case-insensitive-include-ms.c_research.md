# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-include-ms.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-include-ms.c`
Purpose: tests MS-compatibility include normalization with backslashes, mixed escaping, `.` components, and case mismatches. Important symbols/config: several `#include "..\Output\.\Case-Insensitive-Include.h"`-style forms expect warnings and parseable fix-its; one `APath` case is explicitly not diagnosed. Dependencies/integration: `-fms-compatibility` changes path interpretation on case-insensitive filesystems. Risks/study notes: file documents an intentional efficiency tradeoff where some path-component case mismatches are skipped.
