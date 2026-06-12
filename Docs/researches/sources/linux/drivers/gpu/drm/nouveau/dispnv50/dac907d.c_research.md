# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/dac907d.c

## Purpose
This file implements 907d-class DAC output control for newer NV50 display cores where DAC control no longer emits a separate polarity method here.

## Important APIs/Data Structures
- `dac907d_ctrl()` emits `DAC_SET_CONTROL(or)` using NV907D methods.
- `dac907d` is the exported output function table.

## Control Flow
The output commit path calls `dac907d.ctrl` with an output resource id and control word. The function waits for push-buffer space, emits the control method, and returns any wait error.

## Dependencies
It depends on `core.h`, NVIF push helpers, and NV907D class method definitions.

## Integration Points
`core907d`, `core917d`, and related newer core function tables use this DAC backend for analog output resource control.

## Risks
Sync polarity is not programmed in this file, so it must be handled elsewhere for 907d-class hardware if required. The function assumes the caller has already built a valid DAC control word.

## Test/Build Signals
Signals include successful analog output control on 907d-class hardware and no missing sync polarity regressions in modes requiring negative or positive sync.
