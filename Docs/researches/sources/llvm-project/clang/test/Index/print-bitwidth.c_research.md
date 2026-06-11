# Research: sources/llvm-project/clang/test/Index/print-bitwidth.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-bitwidth.c`
Purpose: verify libclang’s bit-field width reporting for named, unnamed, and zero-width fields, and that ordinary fields are excluded. The file uses both a union and a struct containing it.

Important symbols/configuration: `union S` with bit-fields `ac`, anonymous width fields, `clock`, `flag`; `struct X` with bit-fields `light`, `toaster`, plus ordinary `count` and `stat`; `c-index-test -test-print-bitwidth`. Dependencies are C bit-field layout metadata and libclang field introspection. Risk is low but zero-width anonymous fields are a classic corner case.

Study notes: `CHECK-NOT` on `count` and `stat` makes the scope precise: only bit-field declarations should print widths.
