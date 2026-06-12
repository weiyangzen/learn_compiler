# Research: sources/llvm-project/compiler-rt/cmake/caches/hexagon-builtins-baremetal.cmake

## Purpose
This cache preset configures a baremetal Hexagon builtins build for `hexagon-unknown-none-elf`. It forces freestanding, cross-compiling behavior and disables runtime families that require an OS.

## Important APIs/Data Structures
Important cache entries include `LLVM_TARGET_TRIPLE=hexagon-unknown-none-elf`, `COMPILER_RT_DEFAULT_TARGET_TRIPLE=hexagon-unknown-none-elf`, `COMPILER_RT_BUILD_BUILTINS=ON`, `COMPILER_RT_BAREMETAL_BUILD=ON`, `COMPILER_RT_BUILTINS_ENABLE_PIC=OFF`, `COMPILER_RT_SUPPORTED_ARCH=hexagon`, `CAN_TARGET_hexagon=1`, `CMAKE_CROSSCOMPILING=ON`, and forced C/C++ compiler checks. It sets `CMAKE_ASM_FLAGS` to `-G0 -mlong-calls -fno-pic` and C/C++ flags to `-ffreestanding`.

## Control Flow
The preset has no conditionals. It pre-seeds target and capability variables so later configure code does not need to prove host-runner support for Hexagon.

## Dependencies
It depends on a Hexagon-capable compiler and assembler. Baremetal mode avoids pthread and OS dependencies that the target cannot provide.

## Integration Points
`builtin-config-ix.cmake` and `CompilerRTUtils.cmake` consume `COMPILER_RT_SUPPORTED_ARCH`, `CAN_TARGET_hexagon`, and the default triple when selecting and compiling builtins.

## Risks
Forcing compiler checks can hide a misconfigured toolchain until actual compilation. PIC is disabled, so consumers expecting position-independent builtins must not use this preset.

## Test/Build Signals
Configure should report Hexagon as supported without normal host execution checks. Build commands should include freestanding and non-PIC Hexagon flags.
