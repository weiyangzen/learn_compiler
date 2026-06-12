# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.h

## Purpose
Provides inline convenience wrappers around the opaque `nvkm_hwsq` command builder so callers can treat sequencer updates as register-style operations.

## Important APIs/Data Structures
- Key symbols: `hwsq_init`, `hwsq_exec`, `hwsq_rd32`, `hwsq_wr32`, `hwsq_nuke`, `hwsq_mask`, `hwsq_setf`, `hwsq_wait`, `hwsq_wait_vblank`, `hwsq_nsec`.
- Local includes: `<subdev/bus.h>`.
- Data structures and declarations in this header define the local ABI used by sibling translation units.

## Control Flow
`hwsq_init()` creates an encoder, `hwsq_wr32()` and `hwsq_mask()` append register writes, wait/delay helpers append synchronization commands, and `hwsq_exec()` finalizes with optional execution. `struct hwsq_reg` can represent one register, paired registers, or stride/mask-based indexed registers.

## Dependencies
Depends on `subdev/bus.h` declarations for the opaque HWSQ functions and on core MMIO helpers for immediate reads used by `hwsq_rd32()`/`hwsq_mask()`.

## Integration Points
Used by code that needs to batch hardware register programming into a bus sequencer image. The inline layer keeps callers independent from the bytecode encoding in `hwsq.c`.

## Risks
The wrapper can mix immediate MMIO reads with deferred sequencer writes, so callers must understand whether they are computing masks from current hardware or pending state. Incorrect stride/mask setup can write the wrong register lane.

## Test/Build Signals
Compile-time coverage checks inlines against HWSQ prototypes. Runtime signal is successful sequencer execution and expected register state after `hwsq_exec(..., true)`.
