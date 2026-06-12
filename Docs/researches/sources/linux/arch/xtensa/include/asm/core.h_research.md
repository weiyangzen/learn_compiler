# Research: sources/linux/arch/xtensa/include/asm/core.h

## Purpose
Collects core-configuration constants derived from the selected Xtensa CPU variant.

## Important APIs/Data Structures
- Important macros/constants include `_ASM_XTENSA_CORE_H`, `XCHAL_HAVE_DIV32`, `XCHAL_HAVE_EXCLUSIVE`, `XCHAL_HAVE_EXTERN_REGS`, `XCHAL_HAVE_MPU`, `XCHAL_HAVE_VECBASE`, `XCHAL_SPANNING_WAY`, `XCHAL_HAVE_TRAX`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `XCHAL_HW_MIN_VERSION`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `variant/core.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_USER_ABI_DEFAULT`, `CONFIG_USER_ABI_CALL0_PROBE`.

## Integration Points
- Integration happens through declarations and constants consumed by adjacent architecture-specific source files.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `variant/core.h`.
- Compile-time behavior is steered by local macros such as `_ASM_XTENSA_CORE_H`, `XCHAL_HAVE_DIV32`, `XCHAL_HAVE_EXCLUSIVE`, `XCHAL_HAVE_EXTERN_REGS`, `XCHAL_HAVE_MPU`.
- Configuration sensitivity is visible through `CONFIG_USER_ABI_DEFAULT`, `CONFIG_USER_ABI_CALL0_PROBE`.
