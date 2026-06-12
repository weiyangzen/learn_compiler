# Research: sources/linux/drivers/misc/mei/platform-vsc.c

## Purpose
`platform-vsc.c` implements a MEI hardware back end for Intel Visual Sensing Controller devices carried over the local VSC transport layer. It creates a `mei_device` on a platform child supplied by `vsc-tp.c` and translates MEI buffer operations into VSC transport reads and writes.

## Important APIs/data structures
`struct mei_vsc_hw` stores the `struct vsc_tp *` transport, firmware/host readiness flags, write-lock counter, cached receive header/length, and cacheline-aligned TX/RX buffers. `mei_vsc_hw_ops` is the full `struct mei_hw_ops` implementation used by the MEI core. The platform driver is `mei_vsc_drv`, matching `"intel_vsc"`.

## Control flow
Probe obtains `struct vsc_tp *` from platform data, allocates a MEI device with embedded `mei_vsc_hw`, initializes MEI with VSC ops, sets kind `"ivsc"`, registers a transport event callback, registers and starts MEI, and enables runtime PM. `mei_vsc_hw_start()` marks host ready, enables transport interrupts, and polls a VSC read until firmware becomes ready. The event callback runs under `device_lock`, drains readable transport packets through `mei_irq_read_handler()`, dispatches queued writes through `mei_irq_write_handler()`, then completes callbacks. Writes concatenate the MEI header and data into the transport packet and use `vsc_tp_xfer()`.

## Dependencies
The file depends on platform devices, runtime PM, polling helpers, unaligned access, local `mei_dev.h`, and `vsc-tp.h`. It imports the `VSC_TP` namespace.

## Integration points
The VSC transport layer supplies reset, firmware initialization, interrupts, read/write transfer, and event callback registration. The MEI core sees this as a normal hardware provider through `mei_hw_ops`, allowing MEI client enumeration and bus drivers to operate above VSC.

## Risks
The read path validates cached header length against transport response length; mismatches return `-EINVAL` and can trigger reset. `write_lock_cnt` models host-buffer availability and must remain balanced across failures. Probe error handling deregisters MEI, disables interrupts, and clears callbacks, so ordering is important to avoid callbacks into freed state.

## Test/build signals
Build requires VSC transport symbols and MEI core. Runtime signals include creation of the `intel_vsc` platform device by the SPI transport, successful firmware download/init through `vsc_tp_init()`, MEI startup, interrupt-driven event processing, and idle-only suspend acceptance.
