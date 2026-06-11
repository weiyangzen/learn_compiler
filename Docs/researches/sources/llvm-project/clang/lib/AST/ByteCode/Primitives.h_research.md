# Research: sources/llvm-project/clang/lib/AST/ByteCode/Primitives.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Primitives.h`
Provides small shared utilities for primitive-value implementations. `IntegralKind` distinguishes “plain number” from several address-like encodings, and the templated `Compare`, `CheckAddUB`, `CheckSubUB`, and `CheckMulUB` helpers centralize comparison and signed-overflow detection.

Dependencies are Clang comparison categories and LLVM overflow helpers. Integration role: this header underpins arithmetic semantics in the concrete primitive wrapper types.

Risk/study note: unsigned operations intentionally never report UB here, and small unsigned multiply gets a special-case cast to dodge integral-promotion surprises. Callers must understand that these helpers encode language-policy choices, not just math.
