# Research: sources/linux/drivers/video/fbdev/savage/savagefb.h

## Purpose
`savagefb.h` is the private interface for the S3 Savage fbdev driver family. It defines PCI chip IDs, chipset groups, MMIO/BCI register constants, saved register structures, driver-private state, I2C channel state, low-level MMIO/VGA accessors, palette helpers, and cross-file prototypes for I2C and acceleration support.

## Important APIs and Data Structures
- PCI ID macros cover Savage3D, Savage4, Savage2000, Savage/MX/IX, ProSavage, Twister, ProSavageDDR, and SuperSavage variants.
- `savage_chipset` groups adapters into behavior families used by mode setup, memory detection, wait functions, and DDC selection.
- BCI command macros such as `BCI_CMD_RECT`, `BCI_CMD_SRC_MONO`, `BCI_CLIP_*`, `BCI_X_Y()`, and `BCI_SEND()` are used by acceleration code.
- `struct xtimings` stores decoded fb timings before conversion to VGA/Savage registers.
- `struct savage_reg` captures standard VGA registers plus many Savage extended sequencer/CRTC/streams/MMPR values for save/restore and mode programming.
- `struct savagefb_par` is the main private state: PCI device, chipset, I2C channel, current/saved register sets, VGA state, open lock/count, palette, display type, clocks, mapped video/MMIO regions, BCI command buffer pointers, wait callbacks, panel dimensions, depth, and virtual width.
- Inline helpers implement byte/word/dword MMIO access and VGA-indexed register access through the MMIO VGA aperture.

## Control Flow
- This header supports control flow in other files rather than executing it directly.
- `savagefb_driver.c` fills `struct savagefb_par`, selects `SavageWaitIdle`/`SavageWaitFifo`, saves/restores `struct savage_reg`, and uses VGA helpers for all register programming.
- `savagefb_accel.c` uses BCI macros and wait callbacks to emit accelerated rectangle/copy/mono-image commands.
- `savagefb-i2c.c` uses the I2C channel structure and VGA helpers to bit-bang DDC.

## Dependencies
- Includes Linux I2C, bit-bang I2C, mutex, VGA helpers, and the fbdev EDID helper header.
- Assumes MMIO is mapped before inline register access and that `par->mmio.vbase` points to the Savage MMIO register aperture.

## Integration Points
- Shared by all three Savage source files and therefore defines their private ABI.
- Optional prototypes align with Makefile-selected objects for acceleration and I2C.
- The `CONFIG_FB_SAVAGE_ACCEL` guard provides a no-op `savagefb_set_clip()` when acceleration is absent.

## Risks
- The inline `savage_in16()` contains a duplicate unreachable `return`, harmless at runtime but a maintenance smell.
- `vga_in32()` is declared as returning `u8` while it calls `savage_in32()`, truncating values if used as a 32-bit accessor.
- Many chipset grouping macros refer to enum values and depend on ordering; extending the enum incorrectly could change behavior.
- `BCI_SEND()` mutates `par->bci_ptr`, so callers must reset and reserve FIFO space correctly.

## Test and Build Signals
- Build coverage comes from compiling all Savage variants with and without I2C/acceleration.
- Static analysis should flag unreachable code/truncating return types in inline helpers.
- Runtime confidence is indirect: successful PCI probe, mode setting, DDC, accelerated drawing, and VGA restore all validate different parts of this header's contract.
