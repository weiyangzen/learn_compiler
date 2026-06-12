# Research: sources/linux/drivers/usb/host/max3421-hcd.c

## Purpose
`max3421-hcd.c` implements a USB host-controller driver for the Maxim MAX3421E USB-over-SPI chip. It exposes the chip as a USB HCD, performs all sleeping SPI register/FIFO operations in a dedicated kernel thread, schedules URBs across endpoint queues, emulates a one-port root hub with VBUS GPIO-output control, and binds through SPI device ID or device tree.

## Important APIs/Data Structures
- `struct max3421_hcd` is HCD-private state: SPI thread, root-hub state, port status/change bits, endpoint list, frame number, DMA-separated SPI tx/rx buffers, current URB, scheduling pass, interrupt enable mask, mode bits, GPOUT shadow state, and todo flags.
- `struct max3421_ep` is endpoint-private state: USB endpoint pointer, endpoint list node, NAK/retry counters, last-active frame, packet state, and retransmit flag.
- SPI helpers `spi_rd8()`, `spi_wr8()`, `spi_rd_buf()`, and `spi_wr_buf()` implement chip register/FIFO access.
- Transfer functions include `max3421_ctrl_setup()`, `max3421_transfer_in()`, `max3421_transfer_out()`, `max3421_next_transfer()`, `max3421_host_transfer_done()`, and `max3421_urb_done()`.
- Scheduling and maintenance are handled by `max3421_select_and_start_urb()`, `max3421_handle_irqs()`, `max3421_check_unlink()`, and `max3421_spi_thread()`.
- USB HCD callbacks are collected in `max3421_hcd_desc`.
- SPI/platform integration is implemented by `max3421_probe()`, `max3421_remove()`, `max3421_of_vbus_en_pin()`, and module SPI/OF ID tables.

## Control Flow
Probe validates SPI setup and IRQ presence, optionally reads `maxim,vbus-en-pin` from device tree into platform data, validates VBUS GPOUT settings, creates a USB HCD, allocates two small SPI buffers, starts the SPI thread, adds the HCD, and requests the chip IRQ. The hard IRQ wakes the SPI thread, disables the IRQ line through a todo bit, and returns quickly.

The SPI thread configures full-duplex SPI and interrupt polarity, waits for a supported chip revision, then loops until stopped. Each loop processes completed URBs, chip interrupts, new URB scheduling, HCD/port reset requests, unlink checks, and IOPIN updates. Before sleeping it writes the current host interrupt-enable mask and re-enables the external IRQ when requested.

URB enqueue creates endpoint-private state as needed, links the URB to the USB endpoint, resets scheduling to the periodic pass, and wakes the SPI thread. The scheduler first considers interrupt/iso endpoints, then control/bulk endpoints, enforcing simple frame-based fairness and endpoint interval/retransmit constraints. Control transfers progress through setup, transfer, and terminate states. IN transfers wait for receive-data IRQs and read RCVFIFO; OUT transfers write SNDFIFO/SNDBC. Completion reads HRSL, maps errors, handles NAK/retry/retransmit, updates toggles, unlinks the URB, and gives it back outside the HCD lock.

Root-hub control reports one port, toggles VBUS through MAX3421 GPOUT pins, handles port reset through the SPI thread, and stores status/change bits in `port_status`.

## Dependencies
This file depends on Linux SPI, USB HCD, kthread, OF, platform data from `<linux/platform_data/max3421-hcd.h>`, spinlocks, IRQ APIs, and USB pipe/toggle helpers. Hardware behavior is driven through MAX3421 register definitions local to the file.

## Integration Points
- Built as `max3421-hcd.o` under `CONFIG_USB_MAX3421_HCD`, which depends on USB and SPI.
- Matches SPI ID `"max3421"` and OF compatible `"maxim,max3421"`.
- Uses `spi->dev.platform_data` or DT property `maxim,vbus-en-pin` for VBUS power output pin and active level.
- Registers an HCD with USB core callbacks for URB scheduling, root hub status/control, frame number, endpoint disable, and reset/start/stop.

## Risks
- All SPI operations sleep, so the design relies on keeping SPI work in the thread; moving SPI access under spinlock or hard IRQ would be unsafe.
- Isochronous transfers are not practically supported because FIFO size is 64 bytes and transfer code errors out when max packet exceeds that size.
- `max3421_bus_suspend()` and `max3421_bus_resume()` return `-1`, so power-management behavior is incomplete.
- Probe error cleanup stops the SPI thread and releases HCD references, but requested IRQ cleanup only happens after successful request; ordering changes need care.
- VBUS control depends on correct platform data/DT values for GPOUT pin numbering and active level.

## Test/Build Signals
Kconfig builds this driver as module `max3421-hcd` when USB and SPI are enabled. Runtime validation should include SPI revision detection, IRQ wakeups, root-hub power/reset/status flow, enumeration of low- and full-speed devices, control/bulk/interrupt transfers, NAK/retry behavior, URB unlink while current and queued, OF VBUS property parsing, and clean SPI device removal with the kthread stopped.
