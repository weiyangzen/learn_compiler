# Research: sources/llvm-project/clang/test/Driver/native-llvm.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/native-llvm.c`
- Purpose: checks `-flto` link-time behavior on targets without native LLVM bitcode linker support.
- Important configuration: `x86_64-unknown-unknown` should error when linking with `-flto`; `arm-none-eabi` should not.
- Dependencies/integration: exercises `HasNativeLLVMSupport()` policy in the driver.
- Risks/study notes: distinguishes unsupported host-linker flow from embedded-toolchain cases.
