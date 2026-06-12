# Research: sources/linux/arch/powerpc/include/asm/processor.h

## Purpose
Defines the architecture-specific per-thread execution state and related helper APIs for PowerPC processes, including FP/VMX/VSX/SPE/TM state, debug registers, startup state, and low-level CPU utility helpers.

## Important APIs/data structures
Core data structures are `struct thread_fp_state`, `struct thread_vr_state`, `struct debug_reg`, and especially `struct thread_struct`, which aggregates saved register pointers, debug state, per-feature save areas, prctl-visible controls, and architecture-specific bookkeeping. The header also exports `start_thread()`, `INIT_THREAD`, task-register helpers, prctl helpers like `get_fpexc_mode()` and `set_endian()`, FP/VR load-store routines, stack validation helpers, idle hooks, math-emulation hooks, and VMX usercopy helpers.

## Control flow
Task creation and exec paths seed `thread_struct` using `INIT_THREAD` and `start_thread()`. Context-switch and fault paths save and restore optional FP/Altivec/VSX/SPE/TM state based on the feature flags embedded in `thread_struct`, while user-control APIs update endianness, alignment, FP exception, and DEXCR policy state. Spin-wait helpers adjust SMT priority during busy loops, and idle hooks route platform code into architecture-defined low-power entry sequences.

## Dependencies
This header depends on `asm/reg.h`, `asm/ptrace.h`, `linux/thread_info.h`, task-size headers, and hardware-breakpoint types, with many fields only present under feature-specific configs such as `CONFIG_ALTIVEC`, `CONFIG_VSX`, `CONFIG_SPE`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and `CONFIG_PPC64`.

## Integration points
It is central to scheduler context switching, exception entry, exec, ptrace, perf breakpoints, KVM, math emulation, and idle/powersave handling. Several assembly helpers and stack layouts elsewhere in the architecture assume this structure layout and the save-area definitions here.

## Risks
`thread_struct` is layout-sensitive and heavily config-dependent, so changes can silently break assembly save/restore code or ptrace assumptions. The header also combines state for many optional facilities, which makes partial-save bugs or stale feature flags particularly dangerous on platforms using TM, VSX, Altivec, or SPE.

## Test/build signals
Build coverage is broad because almost every PowerPC kernel configuration consumes this header. Runtime confidence requires correct task startup, context switching, signal/ptrace behavior, optional register-state preservation, stack validation, and expected idle-loop behavior across both 32-bit and 64-bit systems.
