# Research: sources/linux/arch/x86/include/asm/pvclock.h

## Purpose
Provides a declaration-heavy architecture header for paravirtual clock ABI and accessors. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `timespec64`, `pvclock_vcpu_time_info`, `pvclock_vsyscall_time_info`
- Functions/helpers surfaced here: `pvclock_clocksource_read`, `pvclock_clocksource_read_nowd`, `pvclock_read_flags`, `pvclock_set_flags`, `pvclock_tsc_khz`, `pvclock_resume`, `pvclock_touch_watchdogs`, `pvclock_set_pvti_cpu0_va`, `pvclock_get_pvti_cpu0_va`, `pvclock_scale_delta`
- Notable macros/constants: `_ASM_X86_PVCLOCK_H`, `PVTI_SIZE`

## Control Flow
The header exposes entry points such as `pvclock_clocksource_read`, `pvclock_clocksource_read_nowd`, `pvclock_read_flags`, `pvclock_set_flags`, `pvclock_tsc_khz` that other x86 code calls as part of its runtime path. Inline helpers like `pvclock_scale_delta`, `pvclock_get_pvti_cpu0_va` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_PVCLOCK_H`, `PVTI_SIZE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/clocksource.h`, `asm/pvclock-abi.h`
- Data/type definitions referenced directly: `timespec64`, `pvclock_vcpu_time_info`, `pvclock_vsyscall_time_info`

## Integration Points
- Acts as the call boundary for implementation units that provide `pvclock_clocksource_read`, `pvclock_clocksource_read_nowd`, `pvclock_read_flags`, `pvclock_set_flags`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `timespec64`, `pvclock_vcpu_time_info`, `pvclock_vsyscall_time_info`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere pvclock.h is included.
- Link/build signal: providers and callers of `pvclock_clocksource_read`, `pvclock_clocksource_read_nowd`, `pvclock_read_flags`, `pvclock_set_flags` must still agree on prototypes and calling convention.
