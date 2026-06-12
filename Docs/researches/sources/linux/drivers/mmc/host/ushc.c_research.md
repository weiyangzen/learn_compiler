# Research: sources/linux/drivers/mmc/host/ushc.c

## Purpose

`ushc.c` implements a USB SD Host Controller driver for CSR USHC version 2 devices. It exposes the USB device as an MMC host, translates MMC requests into USB control and bulk URB sequences, supports SDIO card interrupt signaling, handles card-present changes from an interrupt endpoint, and manages power, bus width, clock, and high-speed mode through vendor control requests.

## Important APIs and Data Structures

- `enum ushc_request` and `enum ushc_request_type` define vendor control requests for capabilities, host control, power, clock, command execution, response reading, and reset.
- `struct ushc_cbw` and `struct ushc_csw` are packed command/status wrappers sent over bulk endpoints.
- `struct ushc_int_data` is the interrupt endpoint payload carrying SDIO interrupt and card-present bits.
- `struct ushc_data` stores USB/MMC pointers, interrupt/CBW/data/CSW URBs and buffers, lock, active request, capability bits, host-control cache, flags, last status, and clock frequency.
- `ushc_ops` exposes `.request`, `.set_ios`, `.get_cd`, and `.enable_sdio_irq`.

## Control Flow

Probe verifies the interface has an endpoint, allocates an MMC host, resets the USB controller, reads and validates capabilities, sets MMC caps and request limits, allocates and fills the interrupt, CBW, data, and CSW URBs, registers the MMC host, and submits the interrupt URB for continuous status reporting.

`ushc_request()` runs under a spinlock, rejects disconnected devices, rejects R2 responses because version 2 firmware does not support them, rejects data requests below 6 MHz due to FIFO limits, fills the CBW with command opcode, block size, and argument, submits the CBW URB, optionally submits a single-SG bulk data URB on endpoint 6 for reads or endpoint 2 for writes, and submits the CSW URB. CBW or data callback errors unlink later URBs. CSW completion maps USB/status bits to command/data errors, fills response word 0, updates transferred bytes, and calls `mmc_request_done()`.

`set_ios()` sends vendor controls for power, 1/4-bit width, clock, and high-speed enable. The interrupt URB callback reports SDIO IRQs only when enabled, suppresses one stale interrupt after disable/enable transitions, reports card-present changes through `mmc_detect_change()`, and resubmits itself. Disconnect marks the device disconnected, kills all URBs, removes the host, and frees buffers.

## Dependencies

- Linux USB core, URB, control message, bulk/int endpoint, and USB device ID APIs.
- Linux MMC host APIs and SDIO IRQ signaling.
- Slab allocation, spinlocks, DMA/scatterlist support through URB SG fields.
- CSR USB device ID `0x0a12:0x5d10`.

## Integration Points

- Registered as a `usb_driver` named `ushc`.
- MMC data transfers use only one scatterlist segment (`mmc->max_segs = 1`) and rely on USB core SG handling in the data URB.
- Card-detect state is cached from the interrupt endpoint and returned by `.get_cd`.
- SDIO IRQ enable is just a driver flag; the interrupt endpoint remains submitted continuously.

## Risks

- The driver submits CBW, data, and CSW URBs back-to-back; error callbacks unlink later URBs, so completion ordering and unlink races are important.
- `current_req` is not cleared in CSW completion, so disconnect/error paths rely on killed URBs and MMC removal rather than an idle marker.
- R2 responses and non-SDIO-style cards are not supported by version 2 firmware.
- Data transfers require clock frequency at least 6 MHz and only one SG segment, limiting request shapes.
- `usb_submit_urb()` is called from the interrupt callback without checking the resubmit return value.

## Test and Build Signals

- Build requires USB and MMC host support.
- Runtime logs include unsupported controller version, controller reset/capability failures, and normal USB/MMC error propagation through request errors.
- Tests should cover probe/disconnect, capability parsing, card-present change interrupts, SDIO IRQ enable/disable with stale interrupt suppression, command-only requests, read/write data URBs, R2 rejection, low-clock data rejection, high-speed and 4-bit `set_ios()`, power off/on, and URB cancellation on failures.

