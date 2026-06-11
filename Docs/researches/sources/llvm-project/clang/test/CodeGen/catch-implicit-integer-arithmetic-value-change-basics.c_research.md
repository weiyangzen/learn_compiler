# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-arithmetic-value-change-basics.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-arithmetic-value-change-basics.c`
Purpose: similar matrix to the earlier conversion test, but only for sanitizer set `implicit-signed-integer-truncation,implicit-integer-sign-change`, intentionally excluding unsigned truncation. Important symbols/configuration: same sixteen conversion functions and expected absence/presence of checks accordingly. Dependencies/integration: validates finer-grained sanitizer-group selection. Risks/study notes: compare directly against `catch-implicit-conversions-basics.c`; the unsigned-int-to-unsigned-char case no longer triggers.
