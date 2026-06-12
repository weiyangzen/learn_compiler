# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.c

## Purpose
- Implements common output-resource object allocation, lookup, and destruction for DAC, SOR, and PIOR resources.

## Important APIs/Data Structures
- Exports `nvkm_ior_find()`, `nvkm_ior_del()`, and `nvkm_ior_new_()`.
- Uses `enum nvkm_ior_type` names `DAC`, `SOR`, and `PIOR` to format stable resource names such as `SOR-0`.
- Initializes `struct nvkm_ior` with function table, owning display, type, ID, HDA support flag, name, and list membership.

## Control Flow
- Lookup scans `disp->iors`, matching type and optionally ID when `id >= 0`.
- Constructor allocates and initializes an IOR, then appends it to `disp->iors`.
- Destructor logs, removes the list node, frees memory, and clears the pointer.

## Dependencies
- Depends on `ior.h` and initialized display IOR lists.
- The constructor receives generation-specific `struct nvkm_ior_func` tables from NV50/GF119/GV100 and wrapper files.

## Integration Points
- Generation SOR/DAC/PIOR constructors call `nvkm_ior_new_()`.
- Output acquisition in `outp.c` searches and assigns IORs with `nvkm_ior_find()`.
- DP/HDMI/backlight/HDA operation tables attached here are used by output and training paths.

## Risks
- IOR list contents drive output routing; duplicate IDs or wrong type values can cause incorrect resource acquisition.
- HDA support is fixed at construction time and affects output selection when audio is requested.

## Test/Build Signals
- Build verifies all generation constructors pass valid function tables.
- Runtime signals include IOR construction logs, correct output-to-OR assignment, and successful route inheritance/acquisition.
