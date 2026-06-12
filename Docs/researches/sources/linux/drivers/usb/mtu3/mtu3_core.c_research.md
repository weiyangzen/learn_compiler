# Research: sources/linux/drivers/usb/mtu3/mtu3_core.c

## Purpose
This file implements MTU3 device-mode hardware bring-up, endpoint FIFO configuration, interrupt handling, and gadget initialization/exit glue.

## Important APIs and Data Structures
It manipulates `struct mtu3`, `struct mtu3_ep`, FIFO bitmaps, endpoint CSRs, and QMU setup state. Public helpers include `mtu3_config_ep()`, `mtu3_deconfig_ep()`, `mtu3_ep_stall_set()`, `mtu3_start()`, `mtu3_stop()`, `mtu3_dev_on_off()`, `ssusb_gadget_init()`, `ssusb_gadget_exit()`, and gadget suspend/resume helpers.

## Control Flow
Hardware init reads IP version/capabilities, clamps speed and U3 capability, resets/enables the device IP, allocates endpoint/QMU memory, initializes CSRs, sets DMA mask, requests the device IRQ, stops the IP for power saving, and registers the gadget UDC. Interrupt handling decodes level-1 bits and dispatches link-speed, USB2 common, USB3 LTSSM, EP0, and QMU handlers. Start powers device mode, initializes CSRs/speed/interrupts, and applies softconnect; stop disables interrupts and powers down.

## Dependencies
The file depends on MTU3 register definitions, QMU helpers, USB gadget core, DMA mask APIs, IRQ APIs, PM runtime calls, and trace/debug hooks.

## Integration Points
`mtu3_plat.c` calls `ssusb_gadget_init/exit/suspend/resume`. `mtu3_gadget.c` uses endpoint configuration, stall, start/stop, and pullup helpers. `mtu3_gadget_ep0.c` handles EP0 interrupts called from `mtu3_irq()`, while QMU functions handle non-control endpoint completion.

## Risks
Endpoint FIFO allocation uses fixed-size bitmaps and hardware-reported FIFO sizes; bad capability data or oversize endpoint configurations can fail endpoint enable. Interrupt handlers run under `mtu->lock` and call gadget/QMU paths that may drop locks around callbacks. PM refcounting around link connect/disconnect must remain balanced.

## Test and Build Signals
Runtime signals include IP version logging, endpoint/FIFO count logging, successful device IRQ registration, UDC registration, link-speed change interrupts setting EP0 maxpacket, QMU completion interrupts, and gadget suspend/resume/reset callbacks firing correctly.
