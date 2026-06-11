# Research: sources/llvm-project/clang/test/Driver/mips-mti.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mips-mti.cpp`
- Purpose: exhaustive driver regression test for the MTI MIPS GCC/sysroot layout. It verifies that Clang chooses the right C++ include roots, sysroot, dynamic linker, crt objects, and `-L` search paths for many ABI/endianness/libc/NaN/microMIPS combinations.
- Important configuration: the matrix varies `--target`, `-EB/-EL`, `-mhard-float/-msoft-float`, `-mabi=32/n32/64`, `-muclibc`, `-mnan=2008`, and `-mmicromips`. FileCheck prefixes encode the expected variant directory names like `mips-r2-hard`, `mipsel-r2-soft`, `micromipsel-r2-hard-nan2008-uclibc`.
- Dependencies/integration: depends on `%S/Inputs/mips_mti_tree` matching the MTI toolchain layout; exercises Clang driver logic that maps target features to multilib/sysroot subdirectories and dynamic linker names.
- Risks/study notes: high fragility by design. Small driver changes in path synthesis, linker naming, or multilib ordering will break many checks. Good file to study the naming scheme Clang expects from this vendor toolchain.
