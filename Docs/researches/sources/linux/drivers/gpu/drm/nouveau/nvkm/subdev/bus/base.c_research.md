# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bus/base.c

## Purpose
Implements the common NVKM bus subdevice wrapper and dispatches init/interrupt callbacks to generation-specific function tables.

## Important APIs/Data Structures
- Key symbols: `nvkm_bus_intr`, `nvkm_bus_init`, `nvkm_bus_dtor`, `nvkm_bus_new_`, `nvkm_bus`.
- Local includes: `"priv.h"`.
- Data model: functions operate on `struct nvkm_bus`, `struct nvkm_subdev`, `struct nvkm_device`, and the generation-specific `struct nvkm_bus_func` callback table.

## Control Flow
`nvkm_bus_new_()` allocates `struct nvkm_bus`, constructs the subdevice, and stores the supplied `nvkm_bus_func`. Subdevice init and interrupt methods simply call the installed generation callbacks.

## Dependencies
Uses `priv.h` for `struct nvkm_bus_func` and shared constructor declarations. Generation files depend on NVKM device MMIO helpers and, where needed, GPIO, thermal, GSP, or timer subdevices.

## Integration Points
Constructors are selected by nouveau chipset/device tables and feed the common bus base. Other subdevices rely on bus interrupt dispatch and optional HWSQ execution services during initialization and power/display sequencing.

## Risks
Hardware register masks are generation-specific. Missing callback coverage, incorrect interrupt acknowledgement, or HWSQ size mismatches can cause lost interrupts, repeated interrupts, or failed sequencer programs.

## Test/Build Signals
Build signal is successful compilation through `subdev/bus/Kbuild`. Runtime signals are clean bus init, expected interrupt routing, and successful HWSQ completion on generations that expose `hwsq_exec`.
