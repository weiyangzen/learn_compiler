# Research: sources/linux/arch/s390/kernel/lgr.c

## Purpose
Tracks Linux Guest Relocation (LGR) environment changes by periodically sampling facility bits and STSI machine/LPAR/VM identity data, then logging changes into the s390 debug facility.

## Important APIs/Data Structures
- `struct lgr_info`: packed snapshot of facility bits, system level, machine identity, LPAR identity, and up to two nested VM levels.
- Global state: `lgr_info_last`, `lgr_info_cur`, page-sized `lgr_page`, timer `lgr_timer`, and debug handle `lgr_dbf`.
- Sampling helpers: `lgr_stsi_1_1_1()`, `lgr_stsi_2_2_2()`, `lgr_stsi_3_2_2()`, `lgr_info_get()`.
- Public hook: `lgr_info_log()`, exported GPL.

## Control Flow
- `lgr_init()` registers a `debugfs`-style s390 debug buffer, records an initial snapshot, emits it, and arms a deferrable timer.
- Each timer firing calls `lgr_info_log()`, which tries to grab a spinlock, resamples current LGR data, compares it with the previous snapshot, and writes a new debug event only when something changed.
- Sampling first stores facility bits via `stfle`, then queries available STSI levels and fills level-specific identity data, converting EBCDIC strings to ASCII.

## Dependencies
- Depends on facility and sysinfo instructions, EBCDIC conversion helpers, timer infrastructure, and the s390 debug tracing facility.

## Integration Points
- `ipl.c` calls `lgr_info_log()` during panic/restart/rekexec-related flows so dumps capture relocation context.
- The periodic timer makes the data available even without explicit shutdown events.

## Risks
- Sampling is best-effort: if `spin_trylock_irqsave()` fails, that interval is skipped.
- Only two VM nesting levels are stored even though hardware can report more, so deep virtualization is intentionally truncated.
- STSI failures silently leave parts of the structure empty, which is acceptable for diagnostics but not authoritative inventory.

## Test/Build Signals
- `device_initcall(lgr_init)` and the existence of the `lgr` debug buffer are runtime signals.
- Validation comes from observing debug events when machine, LPAR, or VM identity changes.
- No dedicated tests are present; this is diagnostic infrastructure.
