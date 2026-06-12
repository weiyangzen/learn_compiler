# Research: sources/linux/arch/sh/boot/romimage/mmcif-sh7724.c

## Purpose
Board-specific ROM-image loader helper at `sources/linux/arch/sh/boot/romimage/mmcif-sh7724.c`. It configures hardware directly so the boot ROM can pull the kernel image from a fixed medium.

## Important APIs/Data Structures
- Functions or entry points: `mmcif_loader`.
- Key macros or constants: `MMCIF_BASE`, `MSTPCR2`, `PTWCR`, `PTXCR`, `PSELA`, `PSELE`, `HIZCRC`, `DRVCRA`.

## Control Flow
The main flow is organized around `mmcif_loader`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/platform_data/sh_mmcif.h>`, `<mach/romimage.h>`.
- Observed subsystem dependencies: `MMIO register access`, `platform-device registration`.

## Integration Points
- Integrates with the ROM-image boot path, where the entry assembly and medium-specific loader cooperate to fetch the kernel payload.
- Call-level integration is visible through symbols such as `mmcif_loader`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.

## Test/Build Signals
- The strongest validation is end-to-end boot progress: decompression or ROM loading must complete far enough to transfer control to the kernel.
