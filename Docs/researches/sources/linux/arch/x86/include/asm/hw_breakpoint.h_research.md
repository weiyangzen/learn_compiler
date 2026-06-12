# Research: sources/linux/arch/x86/include/asm/hw_breakpoint.h

## Purpose
Defines x86 hardware-breakpoint encodings and declares the architecture hooks that install, remove, validate, encode, and decode debug-register breakpoints.

## Important APIs/Data Structures
- Exported or inline routines: `arch_check_bp_in_kernelspace`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_pmu_read`, `hw_breakpoint_pmu_unthrottle`, `encode_dr7`, `decode_dr7`
- Key data structures: structs `arch_hw_breakpoint`, `perf_event_attr`, `perf_event`, `pmu`.
- Important macros/constants: `_I386_HW_BREAKPOINT_H`, `__ARCH_HW_BREAKPOINT_H`, `X86_BREAKPOINT_LEN_X`, `X86_BREAKPOINT_LEN_1`, `X86_BREAKPOINT_LEN_2`, `X86_BREAKPOINT_LEN_4`, `X86_BREAKPOINT_LEN_8`, `X86_BREAKPOINT_EXECUTE`, `X86_BREAKPOINT_WRITE`, `X86_BREAKPOINT_RW`, `HBP_NUM`, `hw_breakpoint_slots`

## Control Flow
Perf breakpoint code validates attributes, encodes DR7 control bits from length/type, installs or removes the breakpoint in hardware, and uses PMU callbacks for read/unthrottle behavior.

## Dependencies
- Direct includes: `<uapi/asm/hw_breakpoint.h>`, `<linux/kdebug.h>`, `<linux/percpu.h>`, `<linux/list.h>`.
- Build signal from the file itself: approximately 77 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Connects perf and kdebug breakpoint infrastructure to the x86 debug-register hardware model.

## Risks
Debug-register programming errors can trap unexpectedly or miss events entirely; kernel/user address-space validation is especially security-sensitive.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
