# Research: sources/linux/include/video/tdfx.h

## Purpose
This header defines register offsets, bit fields, VGA port constants, saved-register state, I2C channel state, and private driver state for the 3dfx Banshee/Voodoo framebuffer driver.

## Important APIs/Data Structures
Macro groups name MMIO register offsets for initialization, PLLs, DAC, hardware cursor, video overlay, desktop scanout, and 2D/3D command blocks. Bit macros define ROPs, command types, busy/retrace status, VGA init bits, pixel format shifts, and DDC/I2C bit locations. Under `__KERNEL__`, `struct banshee_reg` stores VGA and extended register state, `struct tdfxfb_i2c_chan` binds an I2C adapter to the framebuffer private state, and `struct tdfx_par` stores max pixel clock, pseudo-palette, MMIO base, I/O base, write-combine cookie, and optional I2C channels.

## Control Flow
The driver maps MMIO, saves/restores `banshee_reg` state around modes or suspend, programs PLL/DAC/VGA/video registers, and issues 2D commands through `COMMAND_2D`/`LAUNCH_2D` after checking `STATUS_BUSY`. Optional DDC/I2C support toggles bits in `VIDSERPARPORT` through i2c-algo-bit callbacks.

## Dependencies
The header includes Linux I2C and bit-banging headers and depends on kernel MMIO, fbdev, and optional `CONFIG_FB_3DFX_I2C`. It references `struct tdfx_par` forwardly for I2C channel back-pointers.

## Integration Points
Integration points are the 3dfx framebuffer driver's mode-setting, acceleration, hardware cursor, DDC/I2C probing, VGA compatibility, and suspend/resume state handling.

## Risks
Several register names overlap generic names like `STATUS`, so include ordering can matter. The saved state must match the hardware generation. Incorrect I2C bit toggling can break DDC reads, and issuing 2D commands without respecting busy status can corrupt the command stream.

## Test/Build Signals
Build signals include successful compilation with or without `CONFIG_FB_3DFX_I2C`. Runtime signals include correct mode programming, stable cursor and palette behavior, successful DDC reads when enabled, working fill/blit ROPs, and no acceleration hangs.
