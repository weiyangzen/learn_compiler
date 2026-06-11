# Research: sources/llvm-project/llvm/cmake/platforms/Android.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/platforms/Android.cmake`
Purpose: simple Android standalone-toolchain file. Important configuration: sets `CMAKE_SYSTEM_NAME Linux`, defaults compilers to sibling-tree `clang/clang++`, forces `ANDROID=1`, sets `--target arm-linux-androideabi`, sysroot, `-B` toolchain prefix, and `-pie` linker flag. Dependencies: `LLVM_ANDROID_TOOLCHAIN_DIR` and expected bin layout. Integration role: cross-compilation preset for older NDK standalone-toolchain style builds. Risks: hardcodes ARM EABI target and assumes an adjacent `../bin`; not generalized for modern NDK workflows or multiple Android ABIs. Study notes: this is intentionally narrow and legacy-flavored.
