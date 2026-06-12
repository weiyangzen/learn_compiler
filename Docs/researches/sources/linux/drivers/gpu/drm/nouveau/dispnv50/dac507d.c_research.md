# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/dac507d.c

## Purpose
This file implements 507d-class DAC output control for NV50 display cores, including sync polarity programming.

## Important APIs/Data Structures
- `dac507d_ctrl()` emits `DAC_SET_CONTROL(or)` and `DAC_SET_POLARITY(or)` methods.
- `dac507d` is the `struct nv50_outp_func` exported to core function tables.

## Control Flow
When output routing code needs to enable, disable, or configure a DAC output resource, it calls `dac507d.ctrl`. The function derives sync polarity from `nv50_head_atom.or.nhsync` and `nvsync` when a head atom is provided, waits for push space, and emits control plus polarity methods.

## Dependencies
It depends on `core.h`, NVIF push helpers, and NV507D class method definitions.

## Integration Points
`core507d` and `core827d` use this DAC function table. It is called from the generic output commit path through `struct nv50_outp_func`.

## Risks
If `asyh` is NULL, sync polarity defaults to zero, so callers must pass head state when polarity matters. Push-buffer wait failures are propagated but no additional cleanup is done.

## Test/Build Signals
Runtime signals include analog output enable/disable, correct hsync/vsync polarity on modes that require it, and no push wait failures during output control.
