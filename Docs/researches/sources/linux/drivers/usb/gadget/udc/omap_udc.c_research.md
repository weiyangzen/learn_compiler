# Research: sources/linux/drivers/usb/gadget/udc/omap_udc.c

## Purpose

`omap_udc.c` is the Linux USB gadget UDC driver for the OMAP full-speed USB device controller. It exposes an OMAP controller as a `struct usb_gadget`, configures the controller's fixed FIFO layout before pullup/enumeration, handles endpoint request queues with either PIO or OMAP DMA, manages endpoint zero control transfers, handles device-state/OTG/VBUS transitions, and registers as a platform driver named `omap_udc`.

The driver is written around hardware that requires early endpoint/FIFO programming. Instead of relying only on endpoint enable time, it uses the `fifo_mode` module parameter and `omap_udc_setup` to predefine endpoint names, addresses, transfer types, max packet sizes, and FIFO buffer offsets.

## Important APIs and Data Structures

- `omap_ep_ops` implements endpoint operations: `enable`, `disable`, `alloc_request`, `free_request`, `queue`, `dequeue`, and `set_halt`.
- `omap_gadget_ops` implements gadget operations: `get_frame`, `wakeup`, `set_selfpowered`, `vbus_session`, `vbus_draw`, `pullup`, `udc_start`, and `udc_stop`.
- `struct omap_udc`, `struct omap_ep`, and `struct omap_req` are defined in `omap_udc.h` and store global gadget state, per-endpoint state, and per-request state.
- PIO helpers include `use_ep`, `deselect_ep`, `write_packet`, `write_fifo`, `read_packet`, and `read_fifo`.
- DMA helpers include `dma_channel_claim`, `dma_channel_release`, `next_in_dma`, `finish_in_dma`, `next_out_dma`, `finish_out_dma`, `dma_irq`, and `dma_error`.
- Interrupt handlers are split into `omap_udc_irq` for device state, endpoint zero, and DMA; `omap_udc_pio_irq` for non-iso PIO endpoints; and `omap_udc_iso_irq` for SOF-driven ISO PIO endpoints.
- Debug proc support under `CONFIG_USB_GADGET_DEBUG_FILES` uses `proc_udc_show`, `proc_ep_show`, and `proc_otg_show` at `driver/udc`.

## Control Flow

Platform probing starts in `omap_udc_probe`. It reserves the memory resource, enables OMAP16xx clocks long enough for setup, identifies transceiver/HMC mode, calls `omap_udc_setup`, disables pullup, computes the correct clear-halt command, requests the general, PIO, and optional ISO IRQs, stores clocks for later gating, creates the debug proc file, and registers the gadget with `usb_add_gadget_udc_release`.

`omap_udc_setup` clears stale hardware state, allocates the singleton `udc`, initializes the gadget, creates endpoint zero, disables unused endpoint config registers, and then programs endpoint/FIFO layouts according to `fifo_mode`. `omap_ep_setup` writes RX/TX endpoint configuration registers, assigns FIFO buffer offsets, initializes endpoint software state, sets endpoint capabilities, and adds non-ep0 endpoints to `gadget.ep_list`. The final write to `UDC_SYSCON1` locks configuration.

Gadget binding flows through `omap_udc_start`. It halts non-ISO endpoints, resets ep0 state, stores the gadget driver, briefly enables clocks, clears IRQ state, connects to an external transceiver if present, or controls pullup directly. Boards without VBUS sensing force an active VBUS session. `omap_udc_stop` reverses that path: it disables or detaches pullup/transceiver state, quiesces endpoints, clears the driver, and gates clocks.

Endpoint enable validates descriptor type, address, max packet, transfer type, and ISO interval. It clears halt, initializes endpoint queue state, adds ISO endpoints to the ISO list, optionally claims a DMA channel for bulk endpoints, and arms PIO OUT FIFOs when no DMA is available. Disable nukes queued requests, halts the endpoint, removes it from the ISO list, and deletes the PIO timer.

Request queueing in `omap_ep_queue` validates the request and endpoint state, rejects oversized ISO transfers and partial-packet DMA OUT reads, maps DMA if needed, initializes request status/actual fields, and starts the transfer if the endpoint is idle. DMA endpoints call `next_in_dma` or `next_out_dma`; PIO endpoints select the hardware endpoint and call `write_fifo` or `read_fifo`. Endpoint zero has special control-stage handling for pending setup requests and zero-length status stages.

Control traffic is handled by `ep0_irq`. SETUP interrupts clear old ep0 state, read the setup packet, service a small set of standard requests that the hardware/API combination hides or needs locally, and delegate most requests to `driver->setup`. DATA and STATUS stages are advanced through PIO reads/writes and explicit FIFO enable/clear operations. Protocol stalls are issued through `UDC_STALL_CMD` rather than real ep0 halt state.

Device-state changes are handled by `devstate_irq`. It quiesces on reset/attach transitions, updates speed, controls pullup on attach/detach, calls gadget disconnect/suspend/resume callbacks, updates OTG/HNP flags, and acknowledges `UDC_DS_CHG`. DMA completion and PIO/ISO interrupt paths independently advance their endpoint queues and complete requests through `done`.

## Dependencies

- Linux platform driver, USB gadget, USB OTG/PHY, DMA mapping, clock, interrupt, procfs/seq_file, timer, list, and I/O APIs.
- OMAP-specific headers and APIs: `linux/omap-dma.h`, `linux/platform_data/usb-omap1.h`, `linux/soc/ti/omap1-usb.h`, `linux/soc/ti/omap1-soc.h`, and `linux/soc/ti/omap1-io.h`.
- CPU and machine detection helpers such as `cpu_is_omap15xx`, `cpu_is_omap16xx`, `cpu_is_omap1710`, `machine_is_omap_osk`, `machine_is_omap_palmte`, and `machine_is_sx1`.
- Register and structure definitions from local `omap_udc.h`.
- Optional `CONFIG_USB_GADGET_DEBUG_FILES` for proc diagnostics.

## Integration Points

- Registers as a platform driver with alias `platform:omap_udc`.
- Registers and unregisters with the UDC core through `usb_add_gadget_udc_release` and `usb_del_gadget_udc`.
- Integrates with external USB PHY/OTG state through `usb_get_phy`, `otg_set_peripheral`, `otg_start_srp`, `usb_phy_set_power`, and `usb_phy_set_suspend`.
- Exposes board-specific VBUS behavior through `omap_vbus_session` and machine checks for systems without VBUS sensing.
- Uses OMAP DMA logical channels and UDC DMA request registers for bulk endpoint acceleration.
- Provides `/proc/driver/udc` diagnostics when debug files are enabled.

## Risks

- The global singleton `udc` means the driver is not structured for multiple controller instances.
- Endpoint configuration is locked early; incorrect `fifo_mode` selection can make endpoints unavailable or incompatible with gadget functions.
- PIO OUT has a timer workaround for seemingly lost RX ACK IRQs, indicating hardware/IRQ race sensitivity.
- DMA OUT rejects partial-packet reads and has special accounting for OMAP15xx/16xx differences; relaxing those checks risks corrupting request completion lengths.
- Endpoint zero setup handling temporarily updates configuration state before gadget driver success and must roll it back on setup failure.
- Clock gating and VBUS/pullup state are intertwined. Incorrect ordering can leave the device disconnected, keep clocks on, or break wakeup/SRP behavior.
- Several paths call gadget callbacks with the spinlock dropped; endpoint queues can change during completion, setup, suspend/resume, or disconnect callbacks.

## Test and Build Signals

- Build coverage requires OMAP1 SoC support, OMAP DMA APIs, platform data definitions, and USB gadget support.
- Probe logs UDC revision, Mini-AB/OTG mode, HMC mode, transceiver type, selected FIFO mode, and unused FIFO bytes.
- Runtime diagnostics are available at `/proc/driver/udc` when `CONFIG_USB_GADGET_DEBUG_FILES` is enabled.
- Useful tests include full-speed enumeration, SET_CONFIGURATION success/failure, endpoint halt clear/set, PIO IN/OUT transfer queues, DMA bulk IN/OUT, ISO SOF-driven transfers when enabled, suspend/resume, remote wakeup/SRP, VBUS session changes, and gadget bind/unbind.
- The file contains no standalone test harness; meaningful validation needs kernel build plus OMAP hardware or board-level emulation capable of exercising the UDC registers and IRQs.
