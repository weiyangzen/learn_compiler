# Research: sources/linux/drivers/video/fbdev/valkyriefb.h

## Purpose
`valkyriefb.h` defines the hardware register layout and static timing table used by the Valkyrie framebuffer driver. It captures how padded MMIO registers are addressed on m68k versus PowerMac and enumerates the supported Mac video modes, clock programming bytes, framebuffer pitches, and visible resolutions.

## Important APIs/data structures
`VALKYRIE_REG_PADSIZE` changes register spacing based on `CONFIG_MAC`. `struct cmap_regs` models the colormap address and LUT data registers. `struct vpreg` models one padded byte register, and `struct valkyrie_regs` groups mode, depth, status, interrupt, and monitor-sense registers.

`struct valkyrie_regvals` is the timing table entry consumed by `valkyriefb.c`; it contains a mode byte, three clock parameters, pitches indexed by Mac color mode, and horizontal/vertical resolution. `valkyrie_reg_init[]` maps Mac `VMODE_*` indexes to the supported register-value structures.

## Control flow
This header has no executable control flow beyond compile-time selection. When `valkyriefb.c` validates or programs a mode, it indexes `valkyrie_reg_init[vmode - 1]`, uses `pitch[cmode]` to validate depth and compute VRAM, writes `mode`, sends `clock_params` to CUDA, and derives resolution from the entry.

## Dependencies
The file depends on Mac mode constants such as `VMODE_MAX` and `CMODE_*` being included before use by the C file. `CONFIG_MAC` controls register padding and excludes higher-resolution PowerMac-only mode entries. The clock comments encode hardware knowledge but the actual programming mechanism lives in `valkyriefb.c`.

## Integration points
This header is tightly coupled to `valkyriefb.c` and is not a general public API. It is the single supported-mode database for the driver and therefore integrates indirectly with fbdev mode validation, NVRAM mode selection, monitor-sense fallback, VRAM sizing, and hardware register writes.

## Risks
The table is static and sparse; unsupported `VMODE_*` entries are `NULL`, so callers must validate indexes before dereferencing. Pitch entries of `0` mean unsupported color modes, except helper code may derive fallback pitch in VRAM calculations. Mode comments note uncertainty for some 1024x768 timings, so hardware compatibility depends on empirical values. Padding mismatches would corrupt register access on the wrong architecture.

## Test/build signals
Build signals include successful compilation under both `CONFIG_MAC` and non-`CONFIG_MAC` variants. Runtime signals are successful validation of supported modes, correct VRAM pitch calculation, and stable display timing for modes 5, 6, 10, 11, 13, and non-Mac 14, 15, 17.
