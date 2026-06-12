# Research: sources/linux/arch/arm/include/asm/fpstate.h

## Purpose
- 16 or 32 double precision data registers

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- Important data structures include structs `vfp_hard_struct`, `fp_hard_struct`, `fp_soft_struct`, `iwmmxt_struct`.
- Notable macros or constants include `__ASM_ARM_FPSTATE_H`, `FP_HARD_SIZE`, `FP_SOFT_SIZE`, `IWMMXT_SIZE`, `FP_SIZE`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_VFP`, `CONFIG_SMP`, `CONFIG_IWMMXT`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `vfp_hard_struct`, `fp_hard_struct`, `fp_soft_struct`, `iwmmxt_struct`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_VFP`, `CONFIG_SMP`, `CONFIG_IWMMXT`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_FPSTATE_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 3 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
