# Research: sources/linux/arch/x86/kernel/check.c

## Purpose
This file implements the low-memory BIOS corruption checker for x86. It reserves free memory regions within the low 64 KiB (or configured size), zeros them, and periodically scans them for unexpected writes caused by buggy BIOS/firmware behavior during suspend/resume or hotplug-like events.

## Important APIs/Data Structures
- Global policy variables: `memory_corruption_check`, `corruption_check_size`, `corruption_check_period`.
- `struct scan_area scan_areas[MAX_SCAN_AREAS]`: reserved physical low-memory ranges to monitor.
- Early parameter parsers: `set_corruption_check()`, `set_corruption_check_period()`, `set_corruption_check_size()`.
- Runtime entry points: `setup_bios_corruption_check()`, `check_for_bios_corruption()`, `check_corruption()`, `start_periodic_check_for_corruption()`.
- `bios_check_work`: delayed work that reschedules itself.

## Control Flow
Early boot parses three `early_param`s controlling whether checking is enabled, how much low memory to reserve, and how often to rescan it. `setup_bios_corruption_check()` decides the default enable state from Kconfig, rounds the monitored size to pages, walks free memblock ranges below the limit, reserves up to `MAX_SCAN_AREAS` eligible regions, and zero-fills them.

Later, `start_periodic_check_for_corruption()` runs as a `device_initcall`. If scanning is enabled and regions were reserved, it schedules `bios_check_work` immediately. `check_corruption()` calls `check_for_bios_corruption()`, which scans the reserved memory for nonzero words, logs each corruption with both virtual and physical address, zeroes the word again, and emits a one-time warning if any corruption was found. The delayed work then re-arms itself based on `corruption_check_period`.

## Dependencies
- Memblock free-range iteration and reservation APIs.
- Workqueue infrastructure and jiffies scheduling.
- x86 direct-map address translation (`__va`, `__pa`) and boot setup hooks.

## Integration Points
- Called from x86 boot setup to reserve/seed low-memory scan areas.
- Periodic runtime checking is installed via `device_initcall`.
- Exposes behavior through kernel boot parameters `memory_corruption_check`, `memory_corruption_check_period`, and `memory_corruption_check_size`.

## Risks
- Reserving low memory reduces available RAM slightly, though the region is intentionally tiny.
- False negatives are possible if corruption does not hit the reserved regions.
- False positives are unlikely but possible if some legitimate firmware/driver path still writes into those pages.
- The mechanism depends on those pages remaining mapped and otherwise unused.

## Test/Build Signals
- Boot logs show whether areas were reserved and whether periodic scanning is enabled.
- Runtime validation comes from observed corruption reports after firmware-triggering events.
- No dedicated tests exist; usefulness is primarily diagnostic on affected hardware.
