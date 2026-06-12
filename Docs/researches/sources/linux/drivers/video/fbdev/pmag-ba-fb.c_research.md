# Research: sources/linux/drivers/video/fbdev/pmag-ba-fb.c

## Purpose
`pmag-ba-fb.c` supports the DEC PMAG-BA TurboChannel Color Frame Buffer. It maps the BT459 RAMDAC and framebuffer memory, registers a fixed 1024x864 8-bit pseudocolor fbdev device, programs palette entries, and disables the hardware cursor.

## Important APIs/Data Structures
- `struct pmagbafb_par` stores the mapped MMIO base and BT459 DAC pointer.
- `pmagbafb_defined` defines the fixed 1024x864x8 mode, timing values, and sync-on-green behavior.
- `pmagbafb_fix` describes 1 MiB packed-pixel pseudocolor framebuffer memory and MMIO range.
- `dac_write()`/`dac_read()` access byte-wide BT459 registers through spaced 32-bit register slots.
- `pmagbafb_ops` uses default I/O-memory fbdev operations plus `fb_setcolreg`.

## Control Flow
- Module init registers a TurboChannel driver matching `DEC`/`PMAG-BA` unless built-in fb options disable it.
- Probe allocates `fb_info`, allocates a 256-entry color map, installs fbops/fix/var, reserves the TC slot memory resource, maps MMIO, derives the BT459 DAC pointer, maps framebuffer memory, erases the hardware cursor, registers the framebuffer, takes a device reference, and logs registration.
- Palette updates reject indexes outside the cmap length, downshift fbdev 16-bit channels to 8-bit DAC channels, set BT459 low/high address, and write RGB bytes with memory barriers.
- Remove unregisters, unmaps framebuffer and MMIO, releases the TC resource, deallocates cmap, drops the device reference, and releases `fb_info`.

## Dependencies
- Linux TurboChannel bus, fbdev, module, kernel, and type APIs.
- MIPS/asm I/O access and `<video/pmag-ba-fb.h>` for PMAG-BA offsets and BT459 register constants.

## Integration Points
- Registers as `tc_driver` named `pmagbafb` on `tc_bus_type`.
- Provides standard fbdev I/O-memory operations and a hardware palette for pseudocolor console/userspace use.
- Uses TurboChannel resource start as the base for both MMIO and framebuffer offsets.

## Risks
- The hardware cursor is only erased; there is no fbdev cursor implementation to keep it managed afterward.
- The mode is fixed and lacks `fb_check_var`/`fb_set_par`, so mode changes are not supported.
- Resource ownership is for the whole TC slot, so coexistence with other functions in the same slot is not expected.
- Palette writes rely on BT459 register spacing and barriers; incorrect constants can silently corrupt DAC state.

## Test/Build Signals
- Build requires TurboChannel and the PMAG-BA video header.
- Runtime success is framebuffer registration with `PMAG-BA` ID and successful 256-entry cmap allocation.
- Tests should cover palette programming, framebuffer writes/mmap through default ops, cursor disabled state after probe, and clean unbind/rebind.
