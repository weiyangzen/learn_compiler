# Research: sources/linux/tools/arch/x86/include/asm/pvclock.h

## Purpose
`pvclock.h` declares helper functions and inline routines for reading and scaling x86 paravirtual clock data.

## Important APIs/Data Structures
- Public functions include `pvclock_clocksource_read()`, `pvclock_read_flags()`, `pvclock_set_flags()`, `pvclock_tsc_khz()`, `pvclock_resume()`, and `pvclock_touch_watchdogs()`.
- `pvclock_read_begin()` and `pvclock_read_retry()` implement the ABI version-read protocol with read memory barriers.
- `pvclock_scale_delta()` converts TSC deltas using a multiplier and shift.
- `__pvclock_read_cycles()` adds scaled TSC delta to the last hypervisor-provided system time.
- `struct pvclock_vsyscall_time_info` aligns pvclock time info to 64 bytes.

## Control Flow
Readers call `pvclock_read_begin()`, copy fields, compute cycles with `__pvclock_read_cycles()`, then call `pvclock_read_retry()` to detect concurrent updates. `pvclock_scale_delta()` shifts the delta and uses inline x86 multiplication to return a 64-bit scaled value.

## Dependencies
- Includes `asm/barrier.h` and `asm/pvclock-abi.h`.
- Uses architecture-specific inline assembly for i386 and x86_64.
- `CONFIG_PARAVIRT_CLOCK` controls CPU0 pvti accessor declarations versus a NULL stub.

## Integration Points
- Consumed by Xen/KVM paravirtual clocksource code.
- Exposes the ABI structs from `pvclock-abi.h` through safer read helpers.
- Integrates with watchdog and resume paths through declared functions.

## Risks
- Missing barriers can allow inconsistent versioned reads.
- Arithmetic shift or multiplication mistakes produce time drift.
- Non-x86 builds hit `#error implement me!`, so the header is x86-specific.

## Test/Build Signals
- Build should cover both i386 and x86_64 inline assembly paths.
- Runtime tests should compare pvclock time against TSC and wall-clock expectations under vCPU migration/resume.
- Race tests should force version changes and verify retry behavior.
