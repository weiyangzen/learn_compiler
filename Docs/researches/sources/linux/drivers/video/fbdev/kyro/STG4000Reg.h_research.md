# Research: sources/linux/drivers/video/fbdev/kyro/STG4000Reg.h

## Purpose

This header defines the STG4000 register layout, register access macros, bit helpers, and enum values shared by the Kyro framebuffer driver and hardware helper files.

## Important APIs/Data Structures

- `STG_WRITE_REG(reg, data)` and `STG_READ_REG(reg)` access fields of a local `pSTGReg` register pointer using kernel MMIO accessors.
- Bit helpers include `SET_BIT`, `CLEAR_BIT`, `CLEAR_BITS_FRM_TO`, and 16-bit variants.
- Enums define LUT usage, primary pixel formats, overlay blend modes, and overlay pixel formats.
- `typedef struct STG4000REG` lays out named volatile 32-bit registers and explicit filler arrays for hardware gaps, including thread/core control, interrupt, TA, SDRAM, DAC primary/overlay/timing, LUT, and digital video port regions.

## Control Flow

The header has no standalone runtime flow, but its macros execute direct MMIO reads/writes in caller context. Several macros assume a local variable named `tmp` or `usTemp`, so they mutate caller-local state before a later writeback.

## Dependencies

Under `__KERNEL__`, the header includes architecture I/O helpers and uses `readl`/`writel`. It also uses kernel integer types such as `u32`. The layout is consumed by all STG4000 helper C files and `fbdev.c`.

## Integration Points

`STG4000InitDevice.c`, `STG4000Ramdac.c`, `STG4000VTG.c`, `STG4000OverlayDevice.c`, and `fbdev.c` all rely on this register map. The field names used in helper files correspond directly to members of `STG4000REG`.

## Risks

The struct must match hardware offsets exactly; any filler length error shifts subsequent registers. The access and clear macros are not hygienic because they depend on local variable names and include loop variables in macro bodies. The `volatile` register fields plus `__iomem` pointers require disciplined access through MMIO helpers.

## Test/Build Signals

Build signals include successful compilation of all Kyro helper files with matching field names. Runtime signals are indirect: correct core PLL programming, RAMDAC mode setting, VTG timing, overlay setup, and no access faults from mapped MMIO regions.
