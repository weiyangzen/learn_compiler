# Research: sources/linux/arch/x86/include/asm/kvmclock.h

## Purpose
Declares the per-CPU pointer used by the x86 KVM guest clock and provides tiny accessors for the current CPU's pvclock structures.

## Important APIs/Data Structures
- `DECLARE_PER_CPU(struct pvclock_vsyscall_time_info *, hv_clock_per_cpu)` stores the active per-CPU clock page pointer.
- `this_cpu_pvti()` returns the embedded `pvclock_vcpu_time_info` for the current CPU.
- `this_cpu_hvclock()` returns the whole per-CPU `pvclock_vsyscall_time_info` pointer.

## Control Flow
- The accessors simply read the per-CPU pointer and return either the outer structure or its `pvti` member.

## Dependencies
- Depends on per-CPU support and the pvclock structure definitions that are visible through the compilation unit including this header.

## Integration Points
- Used by KVM guest clock and VDSO timekeeping code that needs to reach the hypervisor-populated clock page quickly.

## Risks
- The accessors assume the per-CPU pointer has already been initialized; using them too early would dereference a null or invalid pointer.

## Test/Build Signals
- The file is intentionally small and performance-oriented, which is reflected in the `__always_inline` accessor for the `pvti` field.
