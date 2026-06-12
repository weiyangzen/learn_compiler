# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/Kbuild

## Purpose
- Top-level subdevice build manifest that includes the BAR and ACR subdirectories covered by this group along with other nouveau subdevices.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Object entries: `include $(src)/nvkm/subdev/acr/Kbuild`, `include $(src)/nvkm/subdev/bar/Kbuild`, `include $(src)/nvkm/subdev/bios/Kbuild`, `include $(src)/nvkm/subdev/bus/Kbuild`, `include $(src)/nvkm/subdev/clk/Kbuild`, `include $(src)/nvkm/subdev/devinit/Kbuild`, `include $(src)/nvkm/subdev/fault/Kbuild`, `include $(src)/nvkm/subdev/fb/Kbuild`, `include $(src)/nvkm/subdev/fuse/Kbuild`, `include $(src)/nvkm/subdev/gpio/Kbuild`, `include $(src)/nvkm/subdev/fsp/Kbuild`, `include $(src)/nvkm/subdev/gsp/Kbuild`, plus 15 more.
- The important data structure is the `nvkm-y` object list maintained by this manifest.

## Control Flow
- The build flow appends 27 object entries to `nvkm-y` for this directory.
- Parent Kbuild files include this manifest so these objects become part of the nouveau NVKM build.

## Dependencies
- Kbuild depends on the object paths listed here: `include $(src)/nvkm/subdev/acr/Kbuild`, `include $(src)/nvkm/subdev/bar/Kbuild`, `include $(src)/nvkm/subdev/bios/Kbuild`, `include $(src)/nvkm/subdev/bus/Kbuild`, `include $(src)/nvkm/subdev/clk/Kbuild`, `include $(src)/nvkm/subdev/devinit/Kbuild`, `include $(src)/nvkm/subdev/fault/Kbuild`, `include $(src)/nvkm/subdev/fb/Kbuild`, `include $(src)/nvkm/subdev/fuse/Kbuild`, `include $(src)/nvkm/subdev/gpio/Kbuild`, plus 17 more.
- The manifest is consumed by the parent nouveau build rather than by C include relationships.

## Integration Points
- Participates in the nouveau Kbuild graph for the NVKM modules represented by this subset.
- Changes here affect which objects are compiled into `nvkm-y`.

## Risks
- Missing or extra object entries change the linked driver surface without producing localized C compile errors in this file.
- Ordering is usually not semantic, but omitted common objects can leave chip-specific constructors or helper symbols unresolved.

## Test/Build Signals
- A kernel/nouveau build should show the intended objects linked into `nvkm-y` with no unresolved symbols.
- A useful review signal is comparing the object list here with the constructors referenced by device-family selection code, without editing checklist files.
