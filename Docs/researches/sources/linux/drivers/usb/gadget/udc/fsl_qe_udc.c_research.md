# Research: sources/linux/drivers/usb/gadget/udc/fsl_qe_udc.c

## Purpose
`fsl_qe_udc.c` implements the Freescale QE/CPM USB device controller driver for SoCs such as MPC8360, MPC8323, and MPC8272. It registers a USB gadget UDC, programs QE/CPM USB registers and MURAM parameter blocks, manages endpoint buffer descriptor rings, handles EP0 control transfers, services USB interrupts, and exposes endpoint operations to gadget function drivers.

## Important APIs and Data Structures
The file uses `struct qe_udc`, `struct qe_ep`, `struct qe_req`, and `struct qe_frame` from `fsl_qe_udc.h`. The static `qe_ep0_desc` describes the control endpoint. `qe_ep_ops` implements endpoint enable/disable, request allocation/free, queue/dequeue, and halt. `qe_gadget_ops` implements frame number, UDC start, and UDC stop. The platform driver matches OF compatibles for QE and CPM variants and registers through `module_platform_driver()`.

Important internal helpers include request completion (`done()`, `nuke()`), stall/NACK/normal transitions (`qe_eprx_stall_change()`, `qe_eptx_stall_change()`, `qe_ep0_stall()`, `qe_eprx_nack()`, `qe_eprx_normal()`), transmit FIFO commands, BD initialization/reset/recycling, RX/TX frame handling, EP0 status handling, standard request handling, and IRQ sub-handlers for idle, reset, TX, RX, busy, and TX errors.

## Control Flow
Probe first requires device-tree `mode = "peripheral"`. `qe_udc_config()` allocates the controller object, maps USB parameter RAM from the second address resource, allocates endpoint parameter blocks in MURAM, initializes state and lock, and returns the UDC object. Probe maps controller registers, initializes controller registers, configures the gadget object and endpoints, initializes EP0, allocates zero/status buffers, maps the zero buffer for DMA if needed, sets up the RX tasklet, maps and requests the IRQ, and registers the gadget with `usb_add_gadget_udc_release()`.

When a gadget function binds, `fsl_qe_start()` stores the driver, sets the gadget speed, enables the USB controller, clears events, enables default interrupts, and enters attached/WAIT_FOR_SETUP state. Stop disables the controller, resets EP0 state, nukes EP0 and non-control queues, clears speed and driver pointers, and leaves the UDC quiesced.

Endpoint enable calls `qe_ep_init()`, which validates descriptor type and maxpacket for the active speed, initializes endpoint state, allocates MURAM BD rings, allocates RX/TX frames and RX buffers as required, programs endpoint registers, and leaves hardware NAKing until requests are queued. Request queueing maps or syncs the request buffer, marks the request in progress, adds it to the endpoint queue, starts IN transmission with `ep_req_send()`, sets EP0 data-stage state when needed, or resumes/consumes OUT data with `ep_req_receive()`.

Interrupt flow starts in `qe_udc_irq()`, which masks pending events with enabled interrupts, clears event bits, and dispatches to idle, TX, RX, reset, busy, and TX-error handlers under the UDC spinlock. RX interrupt handling scans initialized OUT-capable endpoints; EP0 setup/data is handled immediately by `qe_ep0_rx()`, while non-control OUT data schedules `ep_rx_tasklet()` when queued requests exist. TX interrupt handling confirms completed BDs and advances EP0 or non-control transmit state. Reset disables hardware, clears address, resets initialized endpoints, completes queued requests with reset status, notifies the gadget core with `usb_gadget_udc_reset()`, and re-enables hardware.

EP0 control flow is built around `WAIT_FOR_SETUP`, `DATA_STATE_XMIT`, `DATA_STATE_NEED_ZLP`, `WAIT_FOR_OUT_STATUS`, and `DATA_STATE_RECV`. Setup packets are copied into `local_setup_buff` and routed through `setup_received_handle()`. The UDC handles standard `GET_STATUS`, `SET_ADDRESS`, and endpoint feature clear/set cases directly when possible, primes status stages with `ep0_prime_status()`, and forwards other setup requests to the gadget driver's `setup()` callback.

## Dependencies
The driver depends on Linux platform and OF APIs, IRQ APIs, tasklets, DMA mapping, USB gadget core, USB chapter 9 definitions, Freescale QE/CPM helpers (`qe_issue_cmd()`, `cpm_command()`, `cpm_muram_alloc()`, `cpm_muram_addr()`, `cpm_muram_free()`), big-endian MMIO accessors, and `struct usb_ctlr`/`struct qe_bd` definitions from architecture headers. It relies on `usb_add_gadget_udc_release()` and `usb_gadget_udc_reset()` from the UDC core.

## Integration Points
Device tree provides compatible string, peripheral mode, register resources, IRQ, and MURAM parameter address. The gadget framework sees a controller named `fsl_qe_udc` with four endpoints: EP0 plus three configurable endpoints. The hardware integration points are USB mode/event/mask/address/endpoint registers, MURAM endpoint parameter blocks, RX/TX BD rings, CPM/QE transmit control commands, and the IRQ line. Gadget function drivers integrate through the standard endpoint ops and EP0 setup callback.

## Risks
The driver has many manual resource paths: MURAM BD rings, endpoint parameter blocks, RX buffers, DMA mappings, tasklet, IRQ, ioremap, and gadget device release must unwind correctly. Several data paths use `virt_to_phys()` first and fall back to DMA mapping only when it returns `DMA_ADDR_INVALID`; that assumption is architecture-sensitive. EP0 state transitions are complex and depend on correct data toggle handling and ZLP/status phase behavior. OUT endpoints NACK when BD space or queued requests are insufficient, then rely on recycling and tasklet scheduling to resume. The IRQ handler calls paths that can drop and reacquire the spinlock through gadget callbacks, so request lists and endpoint state must remain consistent. PM suspend/resume return `-ENOTSUPP`, so system power management coverage is limited.

## Test and Build Signals
Build signals include successful compilation for QE/CPM-capable architectures with the required Freescale headers and OF match table. Runtime signals include probe only on `mode = "peripheral"`, successful MURAM allocation, IRQ request, UDC registration, EP0 enumeration, correct address assignment after TX status, standard GET_STATUS and endpoint halt behavior, bulk/interrupt/iso endpoint enable validation, stable RX tasklet processing under OUT traffic, clean bus reset recovery, and remove-time completion after gadget device release.
