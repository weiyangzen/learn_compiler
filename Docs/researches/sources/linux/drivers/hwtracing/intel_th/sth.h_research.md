# Research: sources/linux/drivers/hwtracing/intel_th/sth.h

## Purpose
`sth.h` defines Software Trace Hub register offsets and the software channel MMIO layout used by `sth.c`.

## Important APIs/data structures
- Register offsets name STH capability registers and global TRIG/TRIG_TS/XSYNC/XSYNC_TS/GERR packet payload registers.
- `struct intel_th_channel` defines the packed per-master/per-channel MMIO window with data, marked data, timestamped data, user, flag, and master-error fields.

## Control flow
This header has no executable code. `sth.c` uses the offsets to read capabilities and emit global packets, and uses `struct intel_th_channel` to address per-channel packet fields.

## Dependencies
It depends on fixed-width integer types and must match the Intel TH STH hardware map.

## Integration points
`sth.c` maps an STH channel resource and treats it as an array of `struct intel_th_channel`. The STM core indirectly relies on `sw_mmiosz = sizeof(struct intel_th_channel)` for mmap sizing.

## Risks
The structure is `__packed`; layout drift or alignment assumptions would break hardware writes. Incorrect offsets can corrupt global STP packet emission. `sw_mmiosz` also constrains mmap width calculation, so structure size is part of the user-facing ABI.

## Test/build signals
Compilation of `sth.c` validates the constants and structure. Runtime validation includes STM writes producing expected STP packet types and mmap policy requests matching page-aligned channel windows.
