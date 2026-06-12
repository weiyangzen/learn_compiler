# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bus/Kbuild

## Purpose
Declares the NVKM bus subdevice object list, including the base dispatch layer, hardware-sequencer encoder, and generation-specific bus interrupt/init implementations.

## Important APIs/Data Structures
- Objects/functions: `nvkm/subdev/bus/base.o`, `nvkm/subdev/bus/hwsq.o`, `nvkm/subdev/bus/nv04.o`, `nvkm/subdev/bus/nv31.o`, `nvkm/subdev/bus/nv50.o`, `nvkm/subdev/bus/g94.o`, `nvkm/subdev/bus/gf100.o`.
- Data structure: `nvkm-y` is the aggregate object list for the nouveau NVKM built-in object.

## Control Flow
Kbuild adds `base.o`, `hwsq.o`, and the NV04/NV31/NV50/G94/GF100 bus implementations to `nvkm-y`. The chipset constructors compiled from those objects supply `nvkm_bus_func` implementations to the common base layer.

## Dependencies
Depends on parent nouveau Kbuild aggregation and the bus public/private headers. The hardware sequencer object is shared by NV50/G94 code through the bus function table.

## Integration Points
This file makes bus constructors and shared HWSQ helpers linkable from nouveau device tables and other NVKM subdevices that need bus interrupt or sequencer services.

## Risks
Forgetting to include a generation object removes chipset support; omitting `hwsq.o` breaks implementations that provide `hwsq_exec`; stale entries fail the kernel build.

## Test/Build Signals
Build success of the nouveau module is the direct signal. Runtime confidence comes from bus interrupt handling and hardware sequencer execution on affected GPU generations.
