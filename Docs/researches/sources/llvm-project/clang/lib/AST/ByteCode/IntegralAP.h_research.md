# Research: sources/llvm-project/clang/lib/AST/ByteCode/IntegralAP.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/IntegralAP.h`
Purpose: Defines arbitrary-precision integer wrappers used when primitive widths exceed built-in host sizes.

Important symbols/configuration: `IntegralAP<Signed>` stores either one word inline or an external `uint64_t *Memory`, plus `BitWidth`; supports conversion, comparison, arithmetic, shifts, serialization, memory bitcasting, sign-aware truncation, and APValue generation. `CheckAddSubMulUB` handles signed overflow detection by widening/truncating via `APSInt`.

Dependencies: Uses Clang `APValue`, comparison categories, LLVM `APInt`/`APSInt`, and `Primitives.h`.

Integration role: Backs `PT_IntAP` and `PT_IntAPS`, complementing `Integral` for non-native-width integers.

Risks: Like `Floating`, ownership is external when memory-backed. `deserialize` expects `Result->BitWidth` to already be set, so callers must initialize shape before loading bytes.

Study notes: Compare with `Floating`: both use “inline if single word, else external memory” storage, but `IntegralAP` puts more responsibility on callers during deserialization.
