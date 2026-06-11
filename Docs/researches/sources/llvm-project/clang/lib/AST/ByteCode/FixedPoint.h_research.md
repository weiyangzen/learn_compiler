# Research: sources/llvm-project/clang/lib/AST/ByteCode/FixedPoint.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/FixedPoint.h`
Purpose: Defines the VM wrapper type for fixed-point values backed by `llvm::APFixedPoint`.

Important symbols/configuration: `FixedPoint` wraps `llvm::APFixedPoint` and exposes conversion helpers (`from`, `toSemantics`, `toFloat`, `toInt`, `toAPSInt`, `toAPValue`), classification/predicate helpers, serialization (`bytesToSerialize`, `serialize`, `deserialize`), comparison, and arithmetic ops (`add`, `sub`, `mul`, `div`, shifts). Several operations such as `rem`, bitwise ops, increment/decrement are stubbed or trivially return success/failure without real behavior.

Dependencies: Uses Clang `APValue` and comparison categories, LLVM `APFixedPoint`, `APInt`, `APSInt`, and float semantics.

Integration role: Serves as the primitive wrapper used by descriptors, opcode decoding, and arithmetic templates when `PrimType` is `PT_FixedPoint`.

Risks: Multiple operations are clearly incomplete placeholders; callers must ensure unsupported operations are never emitted or are handled elsewhere. `truncate()` currently returns `*this`, which is notable if real truncation semantics are expected.

Study notes: Treat this as partial support infrastructure; compare it against `Floating` and `IntegralAP` to see which capabilities are implemented vs deferred.
