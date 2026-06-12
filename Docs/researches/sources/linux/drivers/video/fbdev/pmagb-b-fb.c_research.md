# Research: sources/linux/drivers/video/fbdev/pmagb-b-fb.c

## Purpose
`pmagb-b-fb.c` supports the DEC PMAGB-B TurboChannel Smart Frame Buffer. It maps SFB registers, BT459 DAC registers, and framebuffer memory, derives geometry and clock data from hardware registers, disables the hardware cursor, registers an 8-bit pseudocolor fbdev device, and reports oscillator information.

## Important APIs/Data Structures
- `struct pmagbbfb_par` stores mapped MMIO/framebuffer memory, SFB and DAC register pointers, measured oscillator frequencies, and slot metadata.
- `pmagbbfb_defined` provides shared defaults for 8-bit pseudocolor mode; geometry and timings are filled from hardware by `pmagbbfb_screen_setup()`.
- `pmagbbfb_fix` defines a 2 MiB packed-pixel pseudocolor framebuffer and MMIO size ending at framebuffer offset.
- `sfb_read()`/`sfb_write()` access Smart Frame Buffer registers; `dac_write()`/`dac_read()` access the BT459 DAC; `gp0_write()` selects oscillator lines through GP0.
- `pmagbbfb_ops` uses default I/O-memory fbdev operations and custom palette programming.

## Control Flow
- Module init registers a TurboChannel driver matching `DEC`/`PMAGB-BA`.
- Probe allocates `fb_info`, allocates a 256-entry cmap, installs operations and defaults, reserves the TC slot resource, maps MMIO, derives SFB and DAC pointers, maps framebuffer memory, reads video-base offset to set `screen_base` and usable `screen_size`, erases the cursor, reads SFB timing registers into fbdev var/fix geometry, measures oscillator frequencies, registers fbdev, takes a device reference, and logs oscillator selection.
- Palette programming mirrors PMAG-BA: reject out-of-cmap indexes, downshift to 8-bit RGB, address BT459 cmap, and write RGB channels.
- `pmagbbfb_screen_setup()` decodes horizontal and vertical SFB video registers into x/y resolution, margins, sync lengths, and line length.
- `pmagbbfb_osc_setup()` measures oscillator 0 and 1 against the TurboChannel clock, snaps measured values to known frequencies, disables osc1 if indistinguishable, selects the oscillator, and sets fbdev pixclock.
- Remove unregisters, unmaps framebuffer/MMIO, releases the TC resource, deallocates cmap, drops the device reference, and releases `fb_info`.

## Dependencies
- Linux TurboChannel bus, fbdev, delay, module, kernel, and type APIs.
- MIPS/asm I/O access and `<video/pmagb-b-fb.h>` for PMAGB-B register offsets and bitfield masks.
- `tc_get_speed()` supplies bus speed for oscillator measurement.

## Integration Points
- Registers as `tc_driver` named `pmagbbfb` on `tc_bus_type`.
- Exposes standard fbdev memory operations with hardware-derived geometry rather than a fixed compile-time resolution.
- Uses SFB registers and GP0 oscillator selection while using BT459 only for palette/cursor disable.

## Risks
- Oscillator measurement depends on timing loops, `udelay()`, and TC clock accuracy; incorrect measurement affects reported pixclock.
- `screen_size` subtracts twice the video-base offset from total mapped memory, so assumptions about SFB layout are important.
- Mode changing is not implemented; fbdev var is descriptive of current hardware state.
- The hardware cursor is only erased, not exposed through fbdev cursor operations.
- The fixed ID string is `PMAGB-BA`, which may be confusing next to the file name and device family.

## Test/Build Signals
- Build requires TurboChannel and the PMAGB-B video header.
- Runtime success should log framebuffer registration plus oscillator 0/1 frequencies and selected oscillator.
- Functional checks should validate geometry decoded from SFB registers, palette writes, framebuffer access at the video-base-adjusted `screen_base`, and clean unbind/rebind.
