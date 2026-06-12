# Research: sources/linux/arch/sh/include/asm/hw_breakpoint.h

## Purpose
Defines the SH hardware breakpoint descriptor and perf breakpoint integration surface.

## Important APIs/Data Structures
- Primary callable routines include `arch_check_bp_in_kernelspace`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_pmu_read`, `arch_fill_perf_breakpoint`, `register_sh_ubc`, `arch_bp_generic_fields`, `hw_breakpoint_arch_parse`, ....
- Key data structures or typed layouts include `struct arch_hw_breakpoint`, `struct sh_ubc`, `enum (anonymous)`.
- Important macros and constants include `__ASM_SH_HW_BREAKPOINT_H`, `__ARCH_HW_BREAKPOINT_H`, `HBP_NUM`, `hw_breakpoint_slots(type)`.
- Direct include dependencies visible in the file are `<uapi/asm/hw_breakpoint.h>`, `<linux/kdebug.h>`, `<linux/types.h>`.

## Control Flow
- The file's executable flow is concentrated in `arch_check_bp_in_kernelspace`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_pmu_read`, `arch_fill_perf_breakpoint`, `register_sh_ubc`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<uapi/asm/hw_breakpoint.h>`, `<linux/kdebug.h>`, `<linux/types.h>`.
- Cross-file linkage is visible through extern declarations like `arch_check_bp_in_kernelspace`, `arch_bp_generic_fields`, `hw_breakpoint_arch_parse`, `hw_breakpoint_exceptions_notify`, `arch_fill_perf_breakpoint`, `register_sh_ubc`, `perf_ops_bp`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `arch_check_bp_in_kernelspace`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_pmu_read`, `arch_fill_perf_breakpoint`, `register_sh_ubc`, ....
- File shape signal: this header is 72 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
