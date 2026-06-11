# Research: sources/llvm-project/clang/test/Driver/mips-img.cpp

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-img.cpp`
- Purpose: regression tests for the older IMG MIPS toolchain layout under `-###`.
- Important symbols/configuration: covers `mips32r6` and `mips64r6` with big/little endian and N32/N64 ABIs; `[[TC]]` anchors GCC discovery, and `CHECK-*` prefixes assert different include suffixes and sysroot/libdir variants.
- Dependencies: synthetic `Inputs/mips_img_tree`, `FileCheck`, and libstdc++/sysroot layout assumptions.
- Integration role: verifies the driver’s older IMG multilib mapping, especially how endianness and 64-bit ABI choices alter include and linker paths.
- Risks: narrower than `mips-img-v2.cpp`; no float-mode or microMIPS coverage here, so regressions in those dimensions would be caught elsewhere or not at all.
- Study notes: path conventions are simpler than v2, using suffixes like `/el`, `/mips64r6`, and `/mips64r6/64` rather than the explicit `*-r6-hard` naming.
