# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/pior507d.c

## Purpose
`pior507d.c` implements the PIOR output-resource function table for NV507D/NV837D-style external output resources.

## Important APIs/data structures
It publishes `const struct nv50_outp_func pior507d`. The callbacks are a PIOR control method writer and a caps reader that currently marks DP interlace as supported.

## Control flow
`pior507d_ctrl()` optionally merges hsync/vsync polarity and pixel depth from the head atom into the caller-provided control word, waits for core push space, and emits `PIOR_SET_CONTROL(or)`. Capability setup simply sets `outp->caps.dp_interlace = true`.

## Dependencies
It depends on `core.h`, NVIF push helpers, and `cl507d`/`cl837d` register definitions.

## Integration points
`disp.c` uses the core output function table when enabling/disabling PIOR encoders. PIOR atomic enable computes protocol and depth, then calls this control function through `core->func->pior->ctrl`.

## Risks
This path assumes all supported PIOR resources can advertise DP interlace. Incorrect polarity/depth bit composition directly affects external encoder output.

## Test/build signals
Build validates PIOR field definitions. Runtime signals include PIOR TMDS/DP enable and disable, correct sync polarity, and no core push wait failures.
