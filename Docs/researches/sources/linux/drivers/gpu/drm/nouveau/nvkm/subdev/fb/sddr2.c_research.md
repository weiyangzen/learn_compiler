# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr2.c

## Purpose
`sddr2.c` calculates DDR2 mode register values from Nouveau RAM timing data. It converts BIOS timing fields into the encoded CAS latency, write recovery, DLL, and ODT bits stored in `nvkm_ram.mr`.

## Important APIs/Data Structures
`struct ramxlat` maps human timing values to hardware encodings. `ramddr2_cl` and `ramddr2_wr` encode CL and WR tables. `nvkm_sddr2_calc(struct nvkm_ram *ram)` is the exported calculation entry point for DDR2 mode registers.

## Control Flow
`nvkm_sddr2_calc` selects timing source by `ram->next->bios.timing_ver`. Version `0x10` uses named timing fields and RAM config flags. Version `0x20` extracts packed fields. If timing data is absent or v2 style, it preserves ODT from the existing mode register. It translates CL and WR, validates them, then updates MR0 and MR1 bitfields.

## Dependencies
The file depends on local framebuffer RAM headers `priv.h` and `ram.h`, the `nvkm_ram` state object, and BIOS-derived timing/configuration fields.

## Integration Points
It is called by RAM reclocking code before writing mode registers during memory frequency changes. Its output feeds sequenced MR writes in chipset-specific RAM implementations.

## Risks
Unsupported timing versions return `-ENOSYS`; unsupported CL or WR values return `-EINVAL`. Incorrect BIOS data or stale MR contents can produce invalid memory training or unstable reclocking.

## Test/Build Signals
Build signal is the presence of `nvkm_sddr2_calc` for RAM code references. Runtime signal is successful DDR2 reclock and absence of "Could not calculate MR" errors from callers.
