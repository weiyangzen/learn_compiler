# Research: sources/linux/drivers/video/fbdev/broadsheetfb.c

## Purpose
`broadsheetfb.c` is an fbdev driver for E-Ink Broadsheet display controllers. It is designed to be architecture independent: controller command sequencing, framebuffer setup, deferred updates, and waveform-flash management live here, while physical GPIO/MMIO access is delegated to board-specific callbacks.

## Important APIs/Data Structures
`struct panel_info` and `panel_table[]` describe supported panel dimensions and Broadsheet timing/configuration values. The main runtime state is `struct broadsheetfb_par` from `<video/broadsheetfb.h>`, which provides the `fb_info`, board callback table, panel index, wait queue, IO mutex, and register access functions.

Important functions include command/data helpers (`broadsheet_send_command()`, `broadsheet_send_cmdargs()`, `broadsheet_burst_write()`), register helpers (`broadsheet_write_reg()`, `broadsheet_read_reg()`), SPI flash helpers for waveform storage, display initialization (`broadsheet_init_display()`), full/partial update functions, deferred-IO callbacks, and `broadsheetfb_probe()`/`broadsheetfb_remove()`.

## Control Flow
Probe gets a `struct broadsheet_board` from platform data, pins the board module, allocates `fb_info`, chooses a panel from `board->get_panel_type()`, allocates vmalloc-backed screen memory, initializes deferred fbdev operations, creates a grayscale colormap, asks the board to set up IRQs and low-level hardware, identifies the controller, initializes the display, registers the framebuffer, and creates a write-only `loadstore_waveform` sysfs attribute.

Display writes go through deferred IO. Dirty page lists are sorted, coalesced into vertical spans, and flushed either by `broadsheetfb_dpy_update_pages()` or by a full `broadsheetfb_dpy_update()`. Both paths lock `par->io_lock`, load image data, burst-write packed grayscale data, issue full update commands, wait for display triggers and frame end, and wait for ready. The sysfs waveform path requests `broadsheet.wbf`, validates a size range, and rewrites SPI flash sectors.

## Dependencies
The driver depends on fbdev, deferred IO helpers, vmalloc, firmware loading, platform devices, sysfs attributes, mutexes, delays, and board-specific Broadsheet callback definitions from `<video/broadsheetfb.h>`. Optional transfer paths use either board MMIO callbacks or GPIO-style control/data callbacks.

## Integration Points
Board drivers integrate by registering a platform device named `broadsheetfb` with a populated `struct broadsheet_board`. Userspace integrates through the framebuffer, deferred writes to screen memory, the grayscale color map, and `/sys/.../loadstore_waveform` to program `broadsheet.wbf` into controller flash.

## Risks
The waveform rewrite code is sensitive to address arithmetic and sector-boundary handling. In `broadsheet_spiflash_rewrite_sector()`, offsets copied into the sector buffer are based on absolute addresses in some places, which deserves careful review for nonzero sector starts. Display update paths cast the screen buffer to `u16 *` and assume the expected packing and alignment. Full updates are used even for area updates, which is simpler but slow and power-expensive for e-paper. Long busy waits and sleeps can make failures visible as probe or sysfs latency.

## Test/Build Signals
Build coverage requires the Broadsheet platform header and fbdev deferred sysmem helpers. Runtime validation should check board callback sequencing, panel-type selection, framebuffer registration, deferred update behavior for adjacent and non-adjacent dirty pages, sysfs waveform load success/failure, and SPI flash timeout handling. The module advertises `MODULE_FIRMWARE("broadsheet.wbf")`.
