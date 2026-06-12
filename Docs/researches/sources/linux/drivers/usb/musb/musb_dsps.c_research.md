# Research: sources/linux/drivers/usb/musb/musb_dsps.c

## Purpose
This file is the TI DSPS MUSB wrapper glue layer for AM33xx/DM816-style platforms. It creates the child `musb-hdrc` device, maps wrapper registers, translates wrapper interrupt bits into generic MUSB interrupt fields, handles OTG polling and optional VBUS IRQs, manages wrapper debugfs and PM context, integrates CPPI41 DMA callbacks, and supplies platform-specific babble recovery.

## Important APIs and Data Structures
`struct dsps_musb_wrapper` describes wrapper register offsets and bit positions. `struct dsps_context` stores wrapper register state for suspend. `struct dsps_glue` tracks the parent device, child MUSB device, wrapper data, optional VBUS IRQ, USBSS base, debugfs register set, and babble state. `dsps_ops` supplies `struct musb_platform_ops` for init/exit, enable/disable, mode forcing, recovery, RX interrupt clearing, optional FIFO read override, and optional CPPI41 DMA.

## Control Flow
Probe matches wrapper data, allocates glue, maps USBSS, enables runtime PM, creates a `musb-hdrc` child with resources, IRQ, config values from devicetree, mode, power, and platform ops, then optionally requests a threaded VBUS IRQ for peripheral mode. MUSB init maps the control wrapper resource, obtains PHYs, validates revision, powers the PHY, resets MUSB, clears OTG disable, detects babble control support, starts polling, and creates wrapper debugfs. The DSPS IRQ handler reads endpoint and core wrapper status, maps bits into `musb->int_tx`, `int_rx`, and `int_usb`, acknowledges wrapper status, handles DRVVBUS/VBUS-error state, delegates to `musb_interrupt()`, and schedules polling when needed.

## Dependencies
The file depends on platform resources, OF properties, runtime PM, generic USB PHY lookup, generic PHY APIs, debugfs, MUSB core APIs, optional CPPI41 DMA, USBSS interrupt registers, and device-tree properties such as `mentor,num-eps`, `mentor,ram-bits`, `mentor,multipoint`, and `mentor,power`.

## Integration Points
It registers as `musb-dsps` for `ti,musb-am33xx` and `ti,musb-dm816`, then creates `musb-hdrc`. The wrapper callbacks are consumed by `musb_core.c`. CPPI41 integration adds USBSS packet-descriptor completion IRQ enable/acknowledge behavior. The optional VBUS IRQ feeds the same polling path as the timer by scheduling immediate status checks.

## Risks
DSPS hardware hides or delays OTG-critical state changes, so timer-based polling and resume-work queuing are central and easy to race with runtime PM. Wrapper bit mappings must be correct for endpoint and core interrupts. Babble recovery behavior depends on silicon revision and `MUSB_BABBLE_CTL` interpretation. PM must save wrapper registers in addition to core registers, and DMA USBSS IRQ enable state must be restored.

## Test and Build Signals
Build signals include `CONFIG_USB_MUSB_DSPS`, OF IRQ support, and optional `CONFIG_USB_TI_CPPI41_DMA`. Runtime signals include successful wrapper revision read, child `musb-hdrc` registration, correct endpoint/core interrupt translation, debugfs wrapper `regdump`, working VBUS polling or optional IRQ scheduling, CPPI41 packet descriptor completion acknowledgments, and suspend/resume restoring wrapper mode, interrupt, PHY, and DMA state.
