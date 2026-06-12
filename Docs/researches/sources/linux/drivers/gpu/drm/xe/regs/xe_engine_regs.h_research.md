# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_engine_regs.h

## Purpose
This header defines engine register base addresses and per-engine register offsets used by Xe for render, media, compute, blitter, video, and copy engines.

## Important APIs/data structures
- Engine base macros include render, BSD, VEBOX, compute, blitter, and XEHPC BCS bases.
- Register macros define ring buffer control/status, head/tail/start, context control, preemption, interrupt, timestamp, forcewake, and engine-specific state registers.
- Address helpers and masks encode per-engine register offsets and fields.

## Control flow
There is no executable logic. Engine code selects a base for an engine instance and combines it with register offset macros for MMIO reads/writes.

## Dependencies
It includes `<asm/page.h>` and `regs/xe_reg_defs.h` for page constants and register/mask construction helpers.

## Integration points
Engine initialization, submission, reset, interrupt handling, context switching, hang detection, and workarounds use these register definitions.

## Risks
Engine base selection must match the hardware engine instance. Register fields can differ by platform generation. Incorrect offsets can write to unrelated engine registers and destabilize the GT.

## Test/build signals
Build coverage is engine and GT code. Runtime signals include successful engine discovery, ring programming, interrupt delivery, context execution, and reset/hang handling without MMIO faults.
