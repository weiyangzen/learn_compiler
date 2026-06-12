# Research: sources/linux/drivers/usb/gadget/udc/tegra-xudc.c

## Purpose
This file implements the NVIDIA Tegra XUSB device controller UDC driver. It provides a USB gadget controller backed by Tegra XUDC hardware, including endpoint contexts, TRB transfer rings, event rings, EP0 standard-request handling, port-state handling, role switching from VBUS notifications, PHY/power-domain setup, runtime PM, and SoC-specific quirks.

## Important APIs and Data Structures
The public driver surface is the platform driver `tegra_xudc_driver`, with probe/remove and PM callbacks. Gadget integration is provided through `tegra_xudc_gadget_ops`, including get-frame, wakeup, pullup, UDC start/stop, VBUS draw, and self-powered state. Endpoint integration is through `tegra_xudc_ep_ops` and `tegra_xudc_ep0_ops`.

Key data structures are `struct tegra_xudc`, `struct tegra_xudc_ep`, `struct tegra_xudc_request`, `struct tegra_xudc_trb`, and `struct tegra_xudc_ep_context`. The main controller object owns event rings, endpoint contexts, endpoint array, transfer ring DMA pool, gadget state, setup-packet state machine, current PHY selections, power-domain links, clocks, regulators, delayed work, and SoC flags. `struct tegra_xudc_soc` captures compatible-specific clocks, supplies, PHY count, low-power support, IPFS presence, and hardware quirks.

## Control Flow
Probe allocates `struct tegra_xudc`, matches SoC data, maps `base`, `fpci`, and optional `ipfs` MMIO resources, requests IRQ, obtains clocks/regulators, acquires padctl, enables supplies, gets PHYs and USB PHY notifiers, attaches power domains, initializes PHYs, allocates event rings and endpoint rings, initializes locks/work/completions, enables runtime PM, fills the gadget object, registers the UDC, and registers VBUS notifiers for available USB PHYs.

Runtime enable starts in `tegra_xudc_gadget_start()`: it initializes setup and USB device state, enables EP0, enables controller interrupts and link state events, applies pullup if requested, registers the gadget as OTG peripheral for each USB PHY, and stores the gadget driver. Stop clears OTG peripheral pointers, disables controller interrupt/enable bits, disables EP0, and drops the driver.

Endpoint enable configures descriptors, SuperSpeed companion data, isochronous endpoint accounting, transfer ring reset and link TRB, endpoint context fields, configured-state transition, bandwidth pause/unpause handling for isochronous endpoints, reload, unpause, and unhalt. Queueing maps the request for DMA, computes TRB count and optional ZLP requirements, appends the request to the endpoint queue, emits TRBs into the transfer ring, and rings the endpoint doorbell. Dequeue pauses active hardware, decides whether the hardware dequeue pointer is inside or before the target request, squeezes the ring when needed, completes the request, reloads context for partial transfers, resumes the endpoint, and kicks remaining requests.

EP0 is controlled by a setup-state machine: `WAIT_FOR_SETUP`, data-stage transmit/receive, and status-stage transmit/receive. Setup packet events call `tegra_xudc_handle_ep0_setup_packet()`, which validates sequence quirks, derives the next setup state, handles standard requests locally where possible, delegates class/vendor/configuration requests to the gadget driver, and stalls EP0 on failure. Standard handlers cover GET_STATUS, SET_ADDRESS, SET_SEL, SET_ISOCH_DELAY, SET/CLEAR_FEATURE, endpoint halt, remote wakeup bits, U1/U2 bits, function suspend, and test mode.

Interrupts enter `tegra_xudc_irq()`, check `ST_IP`, acknowledge it, and process the event ring under the spinlock. Event dispatch handles port-status changes, transfer events, and setup-packet events. Transfer completion maps event TRB physical addresses back to endpoint ring entries, finds the owning request, computes actual bytes from residual length, completes requests, advances EP0 state, and kicks pending queues. Error completion codes halt endpoints, reject streams, recover prime-pipe events, nuke requests, or replay queued setup packets after sequence-number errors.

Port handling consumes PORTSC and PORTHALT change bits until stable. It handles reset, warm reset, connect status change, link-state suspend/resume/inactive transitions, compliance errors, Tegra reset workarounds, and disconnect completion. Power management gates by saving `CTRL` and `PORTPM`, stopping controller operation, powering down clocks/regulators, and ungates by restoring supplies/clocks, FPCI/IPFS, device parameters, event rings, endpoint context base, and saved registers.

## Dependencies
Visible dependencies include Linux clock, completion, delay, DMA mapping, DMA pool, IRQ, I/O polling, module, OF, PHY, Tegra XUSB PHY/padctl, power domains, platform device, runtime PM, regulators, USB chapter 9, USB gadget, OTG, USB role, USB PHY, and workqueue APIs. Hardware dependencies are the XUDC register blocks, endpoint context format, TRB format, event ring format, FPCI/IPFS bridge registers, and per-SoC quirks selected by OF compatible.

## Integration Points
The driver binds `nvidia,tegra210-xudc`, `nvidia,tegra186-xudc`, `nvidia,tegra194-xudc`, and `nvidia,tegra234-xudc`. It integrates upward with the USB gadget core through `usb_add_gadget_udc()`, `usb_gadget_set_state()`, endpoint ops, and gadget driver callbacks. It integrates laterally with OTG/USB PHY notifiers to detect VBUS and choose device mode, and downward with padctl, PHY, regulators, clocks, power domains, runtime PM, MMIO, and IRQ delivery.

## Risks
The driver has several tightly coupled ring-pointer invariants: transfer rings reserve the last entry for link TRB, event rings use cycle bits, request cancellation rewrites TRBs and cycle state, and completion lookup depends on physical-to-virtual TRB mapping. Any mismatch among `enq_ptr`, `deq_ptr`, `pcs`, context dequeue pointer, and hardware cycle state can drop or mis-complete requests.

Power and role transitions are complex. VBUS notifier work can power PHYs on/off, system suspend flushes role work and may forcibly disconnect, runtime suspend powergates registers, and disconnect waits for an interrupt-driven completion before power-off. This makes ordering with IRQ synchronization, delayed work cancellation, and `powergated` checks important. EP0 setup sequencing also has hardware-specific risk: invalid sequence-number handling, queued setup replay after sequence errors, and local-vs-delegated standard request handling must preserve USB control transfer ordering.

Some quirk code writes tightly specified timing registers and port-state values; wrong SoC data or unexpected hardware behavior could affect link training, reset, or SuperSpeed operation. The PHY acquisition loop and companion-port matching determine active UTMI/USB3 pairs, so bad padctl data or missing PHYs can prevent device role operation.

## Test/Build Signals
Build signals include successful compilation with Tegra PHY/padctl, generic PHY, USB PHY, regulator, clock, PM domain, runtime PM, DMA, and USB gadget APIs. Runtime signals include successful `usb_add_gadget_udc()` registration under gadget name `tegra-xudc`, VBUS notifier-driven device-mode on/off, EP0 enumeration and standard request handling, transfer event completions with correct `actual` byte counts, clean disconnect completion, and suspend/resume or runtime PM cycles that restore event rings and endpoint context without losing subsequent IRQ processing.
