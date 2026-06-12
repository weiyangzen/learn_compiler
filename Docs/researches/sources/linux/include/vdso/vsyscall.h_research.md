# Research: sources/linux/include/vdso/vsyscall.h

## Purpose
This header exposes architecture vsyscall/vDSO update hooks to generic kernel code.

## Important APIs/Data Structures
It includes architecture-specific `<asm/vdso/vsyscall.h>` and declares `vdso_update_end(unsigned long flags)`.

## Control Flow
Kernel timekeeping update code calls architecture/generic vDSO update begin/end paths around VVAR data changes so sequence counters and architecture state stay consistent.

## Dependencies
It depends on the architecture vDSO vsyscall header for complementary declarations and implementation details.

## Integration Points
It integrates with kernel timekeeping, vDSO data updates, and architecture-specific VVAR/vsyscall maintenance.

## Risks
Update hooks must pair correctly with sequence counter writes; missing end updates can leave readers spinning or reading stale data.

## Test/Build Signals
Signals include successful architecture builds and stable vDSO time reads under frequent clocksource/timekeeping updates.
