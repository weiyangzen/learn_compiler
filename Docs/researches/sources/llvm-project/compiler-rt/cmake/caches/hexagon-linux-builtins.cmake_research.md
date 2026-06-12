# Research: sources/llvm-project/compiler-rt/cmake/caches/hexagon-linux-builtins.cmake

## Purpose
This cache preset configures Hexagon Linux builtins for `hexagon-unknown-linux-musl`. It focuses on compiler-rt builtins and disables sanitizer, profile, and other runtime components.

## Important APIs/Data Structures
The preset sets `LLVM_TARGET_TRIPLE` and `COMPILER_RT_DEFAULT_TARGET_TRIPLE` to `hexagon-unknown-linux-musl`, enables `COMPILER_RT_BUILD_BUILTINS`, disables most other runtime families, sets `COMPILER_RT_BUILTINS_ENABLE_PIC=OFF`, and seeds `COMPILER_RT_SUPPORTED_ARCH=hexagon`. It also sets assembler flags `-G0 -mlong-calls -fno-pic`.

## Control Flow
There is no runtime logic. Values are injected into CMake's cache for later builtins selection.

## Dependencies
It assumes a Hexagon Linux/musl toolchain. Because it does not set baremetal mode, downstream configuration may still consider Linux-specific runtime context, but all non-builtins runtime families are disabled here.

## Integration Points
`builtin-config-ix.cmake` uses the seeded architecture and target triple to build Hexagon builtins. Install directory layout is affected by `LLVM_ENABLE_PER_TARGET_RUNTIME_DIR=OFF`.

## Risks
The preset does not force `CAN_TARGET_hexagon`, so target availability may still depend on surrounding configure state. Non-PIC builtins may not suit all Linux linking scenarios.

## Test/Build Signals
Configure should settle on Hexagon builtins only. Build commands should show Hexagon assembler flags and no sanitizer/profile runtime targets.
