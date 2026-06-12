# Research: sources/linux/drivers/video/fbdev/metronomefb.c

## Purpose

`metronomefb.c` is an fbdev driver for the E-Ink Metronome display controller. It provides a virtual framebuffer, decodes waveform firmware into controller memory, uses board callbacks for physical I/O, and updates the display through deferred I/O.

## Important APIs/Data Structures

`struct epd_frame` defines supported panel frame dimensions, config words, and expected waveform sizes. `struct waveform_hdr` describes the packed firmware header. `metronomefb_ops` supplies deferred sysmem fbdev operations. The driver uses `struct metronomefb_par` and `struct metronome_board` from `<video/metronomefb.h>` for board callbacks and controller memory pointers.

## Control Flow

Probe obtains board platform data, allocates `fb_info`, chooses an EPD frame table entry from `board->get_panel_type()`, allocates virtual framebuffer memory and checksum cache, asks the board to set up contiguous Metronome memory, requests `metronome.wbf`, decodes it with `load_waveform()`, sets up IRQ and controller registers, initializes deferred I/O and colormap, then registers fbdev. Deferred writes swizzle changed pages into Metronome image memory, update checksums, and issue display commands. Remove unregisters fbdev and frees board/memory resources.

## Dependencies

The file depends on platform devices, firmware loading, vmalloc, DMA-capable board memory supplied by another driver, fbdev deferred I/O helpers, wait/IRQ callbacks from board code, and unaligned little-endian access for waveform parsing.

## Integration Points

A board-specific platform driver supplies `struct metronome_board` callbacks such as `setup_fb`, `setup_io`, `setup_irq`, `met_wait_event`, `met_wait_event_intr`, `set_rst`, and `set_stdby`. User space integrates through a grayscale fbdev with deferred updates and firmware loading from `metronome.wbf`.

## Risks

Waveform parsing performs complex index arithmetic and writes decoded data into `metromem_wfm`; malformed firmware could stress bounds assumptions around `mem_idx`. `user_wfm_size` mutates the global frame table entry. Deferred full-range damage paths update the whole display, which can be expensive. Probe has many resource handoff points between core driver and board callbacks.

## Test/Build Signals

Build signals include compilation with fbdev deferred I/O and firmware support. Runtime signals include successful firmware request and checksum validation, board callback success, `/dev/fb*` registration, visible page updates after mmap/write damage, and clean remove freeing board resources.
