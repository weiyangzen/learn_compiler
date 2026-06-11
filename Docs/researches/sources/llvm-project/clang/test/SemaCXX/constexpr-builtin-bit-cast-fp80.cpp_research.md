# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-builtin-bit-cast-fp80.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-builtin-bit-cast-fp80.cpp`
Purpose: target-specific negative coverage for constexpr `__builtin_bit_cast` involving x86 80-bit `long double`. The file fixes the ABI with `-triple i386-pc-linux-gnu`, defines `fp80x2_v` / `fp80x2_s`, and asserts that vector and C-cast style conversions are rejected. Integration role is ABI-sensitive constexpr support gating; risk is padding/layout drift or accidentally enabling unsupported `x86_fp80` folding.
