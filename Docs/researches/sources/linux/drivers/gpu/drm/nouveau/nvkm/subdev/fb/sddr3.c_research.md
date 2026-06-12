# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr3.c

## Purpose
`sddr3.c` computes DDR3 SDRAM mode register programming for Nouveau RAM paths. It translates BIOS timing fields into hardware encodings for CAS latency, CAS write latency, write recovery, DLL state, and ODT.

## Important APIs/Data Structures
`struct ramxlat` and `ramxlat()` provide table-driven translation. `ramddr3_cl`, `ramddr3_wr`, and `ramddr3_cwl` hold encoding maps. `nvkm_sddr3_calc(struct nvkm_ram *ram)` updates `ram->mr[]` for DDR3.

## Control Flow
The function begins from BIOS `timing_ver`. Version `0x10` requires a timing header large enough to include CWL; otherwise it returns `-ENOSYS`. Version `0x20` extracts packed values. It then translates values through the lookup tables and updates mode registers if all encodings are valid.

## Dependencies
The file depends on `priv.h`, `ram.h`, `nvkm_ram`, and BIOS timing/config fields populated by the RAM reclocking target selection logic.

## Integration Points
It plugs into framebuffer RAM code that needs DDR3 mode register values before issuing MR writes through a hardware sequencer.

## Risks
Several table entries are noted as present only in some DDR3 documentation, so compatibility depends on the specific memory device. Returning `-ENOSYS` for short v1 timing headers means some older paths must derive CWL elsewhere.

## Test/Build Signals
Build signal is successful linkage of `nvkm_sddr3_calc`. Runtime signal is stable DDR3 reclocking and no MR-calculation failure in RAM reclock logs.
