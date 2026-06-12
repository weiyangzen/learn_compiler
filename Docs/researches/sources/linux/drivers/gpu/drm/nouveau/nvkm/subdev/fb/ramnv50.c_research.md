# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv50.c

## Purpose
`ramnv50.c` implements NV50-era framebuffer RAM construction, VRAM allocator setup, timing calculation, and memory reclocking sequence generation. It covers hardware-sequenced clock changes for DDR2/GDDR3-style memory on NV50-family chips.

## Important APIs/Data Structures
`struct nv50_ramseq` embeds `struct hwsq` and register descriptors for timing, mode registers, GPIO, PLL, refresh, FIFO, and framebuffer enable state. `struct nv50_ram` embeds `struct nvkm_ram` plus the sequencer. Key functions are `nv50_ram_calc`, `nv50_ram_prog`, `nv50_ram_tidy`, `nv50_fb_vram_rblock`, `nv50_ram_ctor`, and `nv50_ram_new`.

## Control Flow
Construction detects memory type, VRAM size, active partitions, ranks, and allocator block size. Reclock calculation selects a BIOS performance entry, RAM map, strap-specific RAM config, and timings. It builds a hardware sequence that blocks FIFO, disables framebuffer access, enters self-refresh, calculates and programs MPLL, adjusts voltage and ODT GPIOs, exits self-refresh, writes mode and timing registers, resets DLL when needed, re-enables framebuffer, and restores optional bits. `prog` executes the sequence when `NvMemExec` permits; `tidy` discards it.

## Dependencies
The file depends on BIOS perf/PLL/rammap/timing parsers, clock PLL helpers, GPIO helpers, the bus hardware sequencer, and common framebuffer RAM code.

## Integration Points
It is the NV50 RAM backend exposed through `nvkm_ram_func`. It integrates with framebuffer construction, BIOS policy, GPIO voltage/ODT controls, MM VRAM allocation, and the Nouveau config option `NvMemExec`.

## Risks
This is hardware-critical sequencing. Bad BIOS data, unsupported memory type, PLL calculation failure, or register-order mistakes can hang memory access. Several comments mark empirical or chipset-specific behavior, increasing regression risk across NV50 variants.

## Test/Build Signals
Build signal is successful compilation against BIOS, GPIO, PLL, and HWSQ APIs. Runtime signals include valid VRAM size/debug logs, no "invalid/missing" BIOS errors, no "Could not calculate MR" errors, and stable reclocking under `NvMemExec`.
