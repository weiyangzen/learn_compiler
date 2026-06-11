# Research: sources/llvm-project/clang/lib/Headers/fmaintrin.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/fmaintrin.h`
- Purpose: exposes standard x86 FMA (`fma`, effectively FMA3-style) intrinsics for 128-bit and 256-bit float/double vectors and scalar low-lane forms.
- Important symbols/configuration: inclusion requires `__IMMINTRIN_H`; attributes target `"fma"` with 128/256 vector-width constraints and optional `constexpr`.
- Implementation pattern: ordinary add/sub/negated forms use `__builtin_elementwise_fma` plus operand sign manipulation; mixed add/sub lane patterns use `__builtin_ia32_vfmaddsubps/pd` and their 256-bit variants; scalar forms mutate `__A[0]` and return `__A`, preserving upper lanes.
- Dependencies/integration role: this is the front-end intrinsic façade for fused operations, hiding instruction encoding details like `213` operand order from user code.
- Risks: headers encode semantic formulas, not exact register-destination behavior; callers relying on non-fused rounding would get different results; mixed add/sub intrinsics depend on sign-flipping `__C`, so lane parity semantics matter.
- Study notes: contrast with `fma4intrin.h`: same mathematical family, but this header preserves upper lanes in scalar forms and is tied to `target("fma")`, not `target("fma4")`.
