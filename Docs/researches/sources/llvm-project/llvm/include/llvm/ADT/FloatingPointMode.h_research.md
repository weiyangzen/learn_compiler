# Research: sources/llvm-project/llvm/include/llvm/ADT/FloatingPointMode.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/FloatingPointMode.h`
Purpose: shared enums and helpers for floating-point rounding, denormal handling, and `is_fpclass` masks. Important types are `RoundingMode`, `DenormalMode`, `DenormalFPEnv`, and bitmask enum `FPClassTest`, plus parsers/printers and comparison predicates like `cannotOrderStrictlyGreater*`; it depends on `BitmaskEnum`, `StringSwitch`, and raw streams, integrating with IR attributes/options and FP analysis. Risks/study notes: several functions are ABI-declared only here, integer encodings are packed for bitfields so enum values are part of serialization/ABI assumptions, and denormal parsing preserves legacy attribute spellings plus one-component backward compatibility.
