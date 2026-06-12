# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramseq.h

## Purpose
`ramseq.h` is a thin convenience layer over the bus hardware sequencer API for framebuffer RAM reclocking code. It lets RAM code record register reads, writes, masks, waits, delays, and execution without spelling out the embedded `struct hwsq` plumbing each time.

## Important APIs/Data Structures
The file defines only macros. `ram_init`, `ram_exec`, `ram_rd32`, `ram_wr32`, `ram_mask`, `ram_nuke`, `ram_setf`, `ram_wait`, `ram_wait_vblank`, and `ram_nsec` all forward to `hwsq_*` helpers using `(s)->base`. The macros assume the caller's sequencer struct stores registers as members named `r_<token>`, such as `r_0x100200` or `r_mr`.

## Control Flow
There is no standalone control flow. Control is supplied by users such as NV50 RAM reclocking, which first initializes a sequence, appends operations through these macros, then executes or discards the recorded sequence.

## Dependencies
The header depends on `<subdev/bus/hwsq.h>` and on local sequencer structs following the `base` plus `r_` register-member convention.

## Integration Points
It integrates framebuffer RAM implementations with the generic hardware sequencer subsystem, especially for sensitive memory clock transitions where operations must be replayed in a controlled order.

## Risks
The macros provide no type safety beyond C member lookup. A wrong register token becomes a compile error, but an incorrectly initialized `hwsq_reg` member can silently record the wrong MMIO operation.

## Test/Build Signals
Build coverage comes from compiling RAM implementations that include this header. Runtime signal is successful RAM reclocking without sequencer initialization, wait, or register-address failures.
