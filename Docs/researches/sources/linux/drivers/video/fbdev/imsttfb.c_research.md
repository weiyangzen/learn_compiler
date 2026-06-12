# Research: sources/linux/drivers/video/fbdev/imsttfb.c

## Purpose

This file implements the framebuffer driver for IMS TwinTurbo PCI display adapters. It supports IBM 624 and TI TVP3030 RAMDAC variants, programs fixed mode timing tables, exposes accelerated fill/copy operations, handles palette and blanking, and registers as a PCI fbdev driver.

## Important APIs/Data Structures

- Register enums define TwinTurbo drawing/timing registers and IBM/TVP RAMDAC direct and indirect indexes.
- `struct imstt_regvals` stores mode timing, PLL, pitch, and TVP loop-clock parameters.
- `struct imstt_par` stores mapped display-controller registers, colormap/RAMDAC registers, RAMDAC type, initial register values, and pseudo palette.
- `imsttfb_ops` provides fbdev check/set mode, colormap, pan, blank, fillrect, copyarea, imageblit fallback, ioctl, and mmap operations.
- Private ioctls `FBIMSTT_SETREG`, `GETREG`, `SETCMAPREG`, `GETCMAPREG`, `SETIDXREG`, and `GETIDXREG` expose raw register access.

## Control Flow

Probe removes conflicting apertures, allocates `fb_info`, reserves the PCI memory BAR, detects RAMDAC type from PCI ID/Open Firmware node, maps framebuffer, controller, and colormap register windows, then calls `init_imstt()`.

`init_imstt()` determines VRAM size, clears the frame buffer, initializes the controller and RAMDAC defaults, chooses a default mode from PowerMac NVRAM or static defaults, validates mode support, fills fixed info, sets the initial pixel format, allocates the colormap, and registers the framebuffer.

Mode setting calls `compute_imstt_regvals()` for IBM or TVP timing data, toggles RGB555/RGB565 mode, writes controller/RAMDAC timing registers, and updates `pixclock`. Accelerated `fillrect` and `copyarea` program BLT registers after polling `SSTATUS`; image blits fall back to `cfb_imageblit`.

## Dependencies

The file depends on PCI, aperture removal, fbdev, I/O mapping, user-copy helpers, and optional PowerMac NVRAM/macmodes support. It uses endian-aware register access helpers that differ on PowerPC.

## Integration Points

The driver binds through `imsttfb_pci_driver` and `imsttfb_pci_tbl`. It integrates with generic fbdev mode/colormap registration, framebuffer mmap defaults, and optional boot parameters for inverse color, font, and PowerMac vmode/cmode.

## Risks

The private ioctls allow privileged user space to read and write raw controller/RAMDAC registers after minimal bounds checks, which is powerful and risky. The BLT paths busy-wait without timeout helpers. Mode support is table-limited, and unsupported resolutions fail at set-par time. Probe cleanup must unmap three separate windows and release the BAR consistently.

## Test/Build Signals

Build signals include successful PCI fbdev compilation with optional PowerMac blocks. Runtime signals include registration logs showing RAMDAC type, VRAM size, and chip version; correct 8/16/24/32 bpp colormap behavior; stable panning; working accelerated fills/copies; and clean removal with all mappings released.
