# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xxfbdrv.c

## Purpose

`mb862xxfbdrv.c` is the main Fujitsu MB862xx framebuffer driver. It supports OpenFirmware-attached Lime-like controllers and PCI Coral-P/Coral-PA/Carmine controllers, initializes display hardware, registers fbdev, handles palette/mode/panning/blanking, exposes layer-1 capture ioctls, and manages interrupts and sysfs register dumps.

## Important APIs/Data Structures

`mb862xxfb_ops` implements fbdev callbacks. `mb862xxfb_init_fbinfo()` initializes `fb_info` from bootloader state, board-supplied mode, or a default mode. Probe paths fill `struct mb862xxfb_par`. Hardware-specific setup is split across `mb862xx_gdc_init()`, `coralp_init()`, `carmine_init()`, and `init_dram_ctrl()`.

## Control Flow

Module init registers an OF platform driver when Lime support is built and a PCI driver when PCI GDC support is built. Probe allocates `fb_info`, maps framebuffer and MMIO, initializes controller-specific register bases and clocks, requests IRQ, initializes fbdev state, allocates colormap, programs display parameters, registers the framebuffer, and creates a `dispregs` sysfs file. Remove reverses these steps, disables display/interrupts, unmaps resources, and releases fbdev state.

## Dependencies

The driver depends on fbdev core, PCI, OpenFirmware address/IRQ helpers, platform devices, aperture conflict handling, I/O mapping, interrupt handling, optional I2C and acceleration objects, and MB862xx register definitions.

## Integration Points

User space sees standard fbdev plus MB862xx layer-1 ioctls and a read-only `dispregs` sysfs dump. Platform integration is either device-tree compatible strings for Lime/Mint/Coral-like host-bus parts or PCI IDs for Coral-P(A)/Carmine. Optional acceleration and I2C are called through functions declared in `mb862xxfb.h`.

## Risks

`mb862xxfb_check_var()` appears to test pitch using `fbi->var` while mutating the incoming `var`, which may weaken bpp adjustment. Several ioctl cases cast the user `arg` directly to `int *` for enable flags instead of using `copy_from_user()`. Resource unwind paths must match two very different bus models. Register programming assumes fixed memory sizes and board-specific DRAM settings.

## Test/Build Signals

Build signals include successful Lime-only and PCI-only builds plus optional I2C/accel linkage. Runtime signals include probe success, correct bootloader mode reuse or default mode setup, `/dev/fb*` registration, functional blank/pan/palette operations, working layer-1 capture controls, interrupt acknowledgement, and readable `dispregs`.
