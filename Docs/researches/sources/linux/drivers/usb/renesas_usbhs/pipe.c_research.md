# Research: sources/linux/drivers/usb/renesas_usbhs/pipe.c

## Purpose

This file implements USBHS hardware pipe management. It allocates pipes from the SoC pipe table, programs pipe type/direction/buffer/maxpacket/device selection, controls PID/STALL/running state, handles DATA0/1 sequencing, clears buffers, and provides DCP-specific helpers.

## Important APIs/Data Structures

Public in-driver APIs include `usbhs_pipe_name()`, `usbhs_pipe_probe()`, `usbhs_pipe_remove()`, `usbhs_pipe_init()`, `usbhs_pipe_malloc()`, `usbhs_pipe_free()`, DCP allocation/control helpers, pipe enable/disable/stall/status helpers, sequence helpers, transfer-count helpers, FIFO selection, and config update helpers.

The key object is `struct usbhs_pipe`, defined in `pipe.h`. The implementation uses per-pipe flags for used, IN direction, host direction, and running state. It also consumes `renesas_usbhs_driver_pipe_config` entries from driver parameters.

## Control Flow

Probe allocates the pipe array from configured pipe count, verifies pipe zero is DCP, and stores each transfer type. Mode start calls `usbhs_pipe_init()` to clear flags, FIFO associations, queue lists, and hardware buffers.

`usbhs_pipe_malloc()` finds an unused pipe of the requested endpoint type, disables it, waits for a safe barrier state, computes `PIPECFG` from mode/direction/type, computes `PIPEBUF`, writes configuration, clears the pipe, and initializes DATA0. `usbhs_pipe_config_update()` later writes device selection, endpoint number, maxpacket, and double-buffer state. `usbhs_pipe_free()` clears config and releases flags.

PID helpers transition between NAK, BUF, and STALL states while respecting hardware rules. Buffer-clear helpers preserve DATA sequence where needed. Bulk IN transfer counting uses `PIPEnTRN/TRE` registers to avoid large receive corruption.

## Dependencies

The file depends on common register definitions, FIFO DCP clear helper, USB endpoint transfer type constants, platform driver pipe configuration, spinlock discipline supplied by callers, and mode state from `usbhs_mod_is_host()`.

## Integration Points

`mod_host.c` allocates all host pipes at mode start and later attaches endpoints to them. `mod_gadget.c` allocates pipes on endpoint enable. `fifo.c` calls pipe enable/disable, accessibility, sequence, maxpacket, BFRE, transfer count, and FIFO selection helpers. `common.c` initializes pipe storage during probe and removes it at driver removal.

## Risks

Hardware requires careful sequencing before modifying pipe registers: CURPIPE must be clear, PID must be NAK, and busy bits must drain. Direction semantics differ between host and gadget mode, so flag interpretation can be confusing. Randomly mapped PIPEnTRN/TRE addresses are handled by switch statements and only cover supported pipe numbers. Pipe reuse in host mode depends on sequence preservation. DCP has separate register paths and special direction handling.

## Test/Build Signals

Build validation requires `common.h`, `fifo.h`, and Renesas platform pipe configuration definitions. Runtime signals include successful pipe probe, no "1st PIPE is not DCP", successful pipe allocation/configuration, no pipe barrier timeouts, correct STALL/clear behavior, and reliable transfers across DCP, bulk, interrupt, and configured isochronous pipe types.
