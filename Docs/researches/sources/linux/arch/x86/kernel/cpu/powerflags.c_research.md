# Research: sources/linux/arch/x86/kernel/cpu/powerflags.c

## Purpose
This file is a static string table for x86 power-management capability bits. It exists to support human-readable reporting, primarily `/proc/cpuinfo`.

## Important APIs/data structures
- `const char *const x86_power_flags[32]`: indexed by the bit position of `cpuinfo_x86.x86_power`.

## Control flow
There is no executable control flow in this file. Other code reads the array and prints names for set capability bits.

## Dependencies
- Depends on x86 feature/power bit conventions from `<asm/cpufeature.h>`.

## Integration points
- `arch/x86/kernel/cpu/proc.c` uses this table when formatting the `power management` line in `/proc/cpuinfo`.
- Empty strings intentionally suppress output for bits that map elsewhere or are intentionally unnamed.

## Risks
- The file is intentionally data-only; the main maintenance risk is index drift if bit definitions change.
- Missing or misplaced strings can silently produce misleading `/proc/cpuinfo` output.

## Test/build signals
- Very low build risk: a simple constant table compiled into x86 CPU code.
- Runtime signal is indirect: `/proc/cpuinfo` formatting should show expected power capability names.
