# Research: sources/linux/drivers/gpu/drm/xe/xe_pcode.h

## Purpose
`xe_pcode.h` declares the public PCODE firmware mailbox API used by Xe subsystems.

## Important APIs/Data Structures
- `xe_pcode_init()` initializes per-tile PCODE state.
- `xe_pcode_probe_early()` and `xe_pcode_ready()` validate firmware readiness.
- `xe_pcode_init_min_freq_table()` initializes PCODE frequency/QOS table data.
- `xe_pcode_read()`, `xe_pcode_write_timeout()`, `xe_pcode_write64_timeout()`, and `xe_pcode_request()` provide mailbox operations.
- `xe_pcode_write()` is a one-millisecond timeout convenience macro.
- `PCODE_MBOX()` packs command and parameter fields into a mailbox selector.

## Control Flow
The header has no runtime flow. It defines the call surface implemented in `xe_pcode.c` and the mailbox-packing macro used by callers.

## Dependencies
It includes Linux integer types and forward-declares Xe device/tile structures. `PCODE_MBOX()` relies on field masks from `xe_pcode_api.h` being visible to users that need the macro.

## Integration Points
- Probe and PM code use readiness helpers.
- Power/frequency, thermal, fan, late-binding, and platform code use mailbox commands through this API.
- The timeout variants let call sites choose mailbox latency expectations.

## Risks
- Callers must use the right mailbox command/subcommand packing for the target PCODE API.
- Timeout selection affects both responsiveness and false failure risk.
- Most functions return firmware-derived errno values, so callers must not collapse all failures into generic probe errors when diagnostics matter.

## Test/Build Signals
- Compile/link coverage catches API drift.
- Runtime signals include successful probe, resume, and feature-specific mailbox reads/writes.
