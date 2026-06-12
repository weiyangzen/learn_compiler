# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_gt_regs.h

## Purpose
This header is a broad register-definition catalog for Xe GT-level hardware, including forcewake, GMD IDs, clocks, topology, OA/performance, power, cache, TLB, thread, media, and workaround-related registers.

## Important APIs/data structures
- Macros define media GT GSI ranges, mirror target registers, RPM and clock fields, forcewake acknowledgements, `GMD_ID` fields, GT topology registers, MCR registers, OA/performance registers, cache/TLB controls, engine and slice masks, and many platform-specific fields.
- Definitions use Xe register helpers for ordinary, MCR, masked, and indexed register construction.
- Bitfield masks and shifts define hardware-visible fields such as architecture/release IDs, CTC shift parameters, EU/thread controls, and cache flush controls.

## Control flow
There is no executable logic. GT setup, discovery, workarounds, power management, perf, and reset code read and write these registers according to platform capabilities.

## Dependencies
It includes `regs/xe_reg_defs.h` for register constructors and field helpers.

## Integration points
This is a central include for Xe GT code. It supports hardware identification, forcewake sequencing, topology discovery, media GT access, workaround programming, performance counters, and low-level cache or TLB management.

## Risks
The file contains many generation-specific registers with similar names and overlapping fields. Callers must gate accesses by platform, IP version, and GT type. Incorrect MCR or masked-register usage can write unintended replicated registers.

## Test/build signals
Build coverage is broad across GT modules. Runtime signals include correct GT discovery, successful forcewake and reset flows, valid topology/perf data, clean cache/TLB operations, and no MMIO faults on platform-gated accesses.
