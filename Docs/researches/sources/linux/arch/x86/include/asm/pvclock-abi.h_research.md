# Research: sources/linux/arch/x86/include/asm/pvclock-abi.h

## Purpose
Provides a thin wrapper/ABI header for paravirtual clock ABI and accessors. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pvclock_vcpu_time_info`, `pvclock_wall_clock`
- Notable macros/constants: `_ASM_X86_PVCLOCK_ABI_H`, `PVCLOCK_TSC_STABLE_BIT`, `PVCLOCK_GUEST_STOPPED`, `PVCLOCK_COUNTS_FROM_ZERO`

## Control Flow
Macro definitions such as `_ASM_X86_PVCLOCK_ABI_H`, `PVCLOCK_TSC_STABLE_BIT`, `PVCLOCK_GUEST_STOPPED`, `PVCLOCK_COUNTS_FROM_ZERO` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.
- Data/type definitions referenced directly: `pvclock_vcpu_time_info`, `pvclock_wall_clock`

## Integration Points
- Its type layouts are consumed across subsystem boundaries; notable structures include `pvclock_vcpu_time_info`, `pvclock_wall_clock`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- The file participates in an ABI/shared contract, so compatibility matters more than local cleanliness.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere pvclock-abi.h is included.
