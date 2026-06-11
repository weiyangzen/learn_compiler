# Research: sources/llvm-project/clang/test/Driver/mips-img-v2.cpp

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-img-v2.cpp`
- Purpose: validates driver behavior for the IMG v2 MIPS toolchain layout, especially R6 multilib selection.
- Important symbols/configuration: cases span big/little endian, O32/N32/N64, hard vs soft float, and microMIPS; expected directory names encode full multilib identity such as `mips-r6-hard/lib32` or `micromipsel-r6-soft/lib`.
- Dependencies: `--gcc-toolchain=%S/Inputs/mips_img_v2_tree`, `-stdlib=libstdc++`, `FileCheck`, and synthetic sysroot/libstdc++ layouts.
- Integration role: checks that Clang resolves include paths, sysroots, crt objects, library search paths, and dynamic linker names according to IMG v2’s multilib naming scheme.
- Risks: tightly coupled to exact directory naming in the fake toolchain; only representative mode combinations are covered, not every possible R6 variant.
- Study notes: unlike the FSF matrix, the multilib key is a compact toolchain-specific token (`mips-r6-hard`, `mipsel-r6-soft`, `micromips-r6-hard`, etc.) reused consistently for include/lib/sysroot lookup.
