# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/sorc37d.c

## Purpose
`sorc37d.c` implements C37D-era SOR control and capability reporting using the newer caps object instead of the shared notifier buffer.

## Important APIs/data structures
It publishes `const struct nv50_outp_func sorc37d`, containing SOR control and caps callbacks.

## Control flow
The control callback waits for push-buffer space and emits `NVC37D SOR_SET_CONTROL(or)`. The caps callback reads a register-like value from `disp->caps` at `0x000144 + or * 8` and derives `dp_interlace` from bit `0x04000000`.

## Dependencies
It depends on `core.h`, `pushc37b`, and `clc37d` definitions. It uses `nvif_rd32()` on `disp->caps`.

## Integration points
Selected by the display core for GV100/Turing-style SOR resources. `disp.c` uses it through normal SOR encoder creation and atomic enable/disable.

## Risks
The caps object must be mapped and initialized before `get_caps()` runs. Hard-coded capability offsets are brittle across display classes and must match the selected core class.

## Test/build signals
Build validates C37D method definitions. Runtime signals include SOR output enable, correct DP interlace capability reporting from caps, and no caps-object read faults.
