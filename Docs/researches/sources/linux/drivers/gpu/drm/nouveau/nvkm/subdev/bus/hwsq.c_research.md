# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.c

## Purpose
Encodes hardware sequencer bytecode used by bus implementations to batch register writes, flag operations, waits, vblank synchronization, and delays.

## Important APIs/Data Structures
- Key symbols: `hwsq_cmd`, `nvkm_hwsq_init`, `nvkm_hwsq_fini`, `nvkm_hwsq_wr32`, `nvkm_hwsq_setf`, `nvkm_hwsq_wait`, `nvkm_hwsq_wait_vblank`, `nvkm_hwsq_nsec`.
- Local includes: `"priv.h"`.
- Data model: functions operate on `struct nvkm_bus`, `struct nvkm_subdev`, `struct nvkm_device`, and the generation-specific `struct nvkm_bus_func` callback table.

## Control Flow
`nvkm_hwsq_init()` allocates a 512-byte command buffer, append helpers emit compact opcodes, and `nvkm_hwsq_fini()` pads, bounds-checks against `bus->func->hwsq_size`, optionally executes via `hwsq_exec`, logs failing words, and frees the encoder.

## Dependencies
Uses `priv.h` for `struct nvkm_bus_func` and shared constructor declarations. Generation files depend on NVKM device MMIO helpers and, where needed, GPIO, thermal, GSP, or timer subdevices.

## Integration Points
Constructors are selected by nouveau chipset/device tables and feed the common bus base. Other subdevices rely on bus interrupt dispatch and optional HWSQ execution services during initialization and power/display sequencing.

## Risks
Hardware register masks are generation-specific. Missing callback coverage, incorrect interrupt acknowledgement, or HWSQ size mismatches can cause lost interrupts, repeated interrupts, or failed sequencer programs.

## Test/Build Signals
Build signal is successful compilation through `subdev/bus/Kbuild`. Runtime signals are clean bus init, expected interrupt routing, and successful HWSQ completion on generations that expose `hwsq_exec`.
