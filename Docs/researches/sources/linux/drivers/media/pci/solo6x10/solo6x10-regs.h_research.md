# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-regs.h

## Purpose
This header defines the SOLO6x10 memory-mapped register interface: register offsets, bit masks, and field-construction macros for system, DMA, interrupt, video input/output, capture, encoder/decoder, GPIO, I2C, UART, timer, audio, and watchdog blocks.

## Important APIs and Data Structures
The file is macro-only. Important register groups include `SOLO_SYS_CFG`, `SOLO_DMA_CTRL`, `SOLO_IRQ_STAT/MASK`, `SOLO_P2M_*`, `SOLO_VI_*`, `SOLO_VO_*`, `SOLO_CAP_*`, `SOLO_VE_*`, `SOLO_VD_*`, `SOLO_GPIO_*`, `SOLO_IIC_*`, `SOLO_UART_*`, `SOLO_AUDIO_*`, and `SOLO_WATCHDOG`.

Field macros such as `SOLO_P2M_COPY_SIZE(n)`, `SOLO_VI_WIN_CHANNEL(n)`, `SOLO_AUDIO_FDMA_BASE(n)`, and `SOLO_VE_CH_QP(ch)` encode values into hardware bit positions. `SOLO_IRQ_P2M(n)` and related IRQ masks define how subsystem interrupt control is shared.

The header includes `solo6x10-offsets.h`, so register programming can combine offsets with SDRAM-region macros.

## Control Flow
There is no control flow. Driver C files use these constants with `solo_reg_read()` and `solo_reg_write()` from `solo6x10.h` to program hardware.

## Dependencies
The header depends on `<linux/bitops.h>` for `BIT()` and on the SDRAM layout header. It is consumed by every SOLO subsystem through `solo6x10.h`.

## Integration Points
This is the central ABI between software and the SOLO hardware. P2M, I2C, GPIO, V4L2 display, V4L2 encoder, Techwell/SAA setup, motion detection, and G.723 audio all reference these definitions.

## Risks
Incorrect bit shifts or offsets can cause silent hardware misprogramming across multiple subsystems. Some comments identify undocumented fields and 6110-only registers, so generic changes can regress one chip family. Many macros do not mask inputs, relying on callers to pass values within hardware limits.

## Test and Build Signals
Compilation only validates macro syntax. Runtime validation is distributed: IRQ masks must enable the correct handlers, P2M transfers must complete, video windows and formats must display correctly, I2C transfers must reach external chips, GPIOs must map to expected pins, and audio FDMA must use the correct base and status registers.
