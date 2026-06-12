# Research: sources/linux/drivers/video/fbdev/riva/rivafb.h

## Purpose
`rivafb.h` is the private shared header for the RIVA framebuffer driver. It defines VGA state sizes, DDC GPIO masks, saved register state, I2C channel state, the main per-device private data structure, and cross-file prototypes used by `fbdev.c`, `nv_driver.c`, and `rivafb-i2c.c`.

## Important APIs/Data Structures
`struct riva_regs` stores standard VGA attribute, CRTC, graphics, sequencer, misc-output registers plus extended `RIVA_HW_STATE`. `struct riva_i2c_chan` wraps a bit-banged I2C adapter and its DDC base. `struct riva_par` is the central per-framebuffer private object, containing `RIVA_HW_INST`, pseudo palettes, MMIO base, dot-clock limit, initial/current mode state, optional x86 VGA state, open lock/refcount, EDID pointer, chipset, CRTC/flat-panel flags, PCI device, cursor flag, write-combine cookie, and three I2C channels. Prototypes expose `riva_common_setup()`, `riva_get_memlen()`, `riva_get_maxdclk()`, and I2C helpers.

## Control Flow
The header itself has no runtime control flow. It defines the state that `rivafb_probe()` allocates inside `fb_info`, that `rivafb_open()` saves into `initial_state`, that `rivafb_set_par()` updates through `current_state`, and that `rivafb_remove()` tears down. It also defines the cross-file calls used in probe and EDID paths.

## Dependencies
The header depends on Linux fbdev, VGA save/restore support, I2C core, `i2c-algo-bit`, and the low-level `riva_hw.h` interface. Because it embeds `RIVA_HW_INST` and `RIVA_HW_STATE`, all users of `rivafb.h` inherit the hardware-layer layout and MMIO abstractions.

## Integration Points
Every RIVA source file in this work item includes or depends on this header. `fbdev.c` uses nearly every field in `struct riva_par`. `nv_driver.c` fills `riva_par::riva` MMIO pointers and display-routing fields. `rivafb-i2c.c` uses `chan[]` and DDC masks to expose EDID buses. The `NUM_*_REGS` constants coordinate standard VGA save/load loops in `fbdev.c`.

## Risks
`struct riva_par` mixes resource ownership, hardware state, mode state, policy flags, and I2C data, so lifetime mistakes can affect unrelated subsystems. `EDID` sometimes points to firmware-owned data and sometimes to dynamically allocated I2C data, making cleanup conditional on the acquisition path. The I2C prototypes are unconditional even though their users are gated by `CONFIG_FB_RIVA_I2C`, so build integration must provide the file when the option is enabled.

## Test/Build Signals
Build signal is successful compilation of the RIVA driver with this header included across fbdev, hardware setup, and I2C files. Runtime signals include correct state save/restore on open/release, stable mode switches using `current_state`, successful EDID channel management, and clean resource release using fields stored in `struct riva_par`.
