# Research: sources/linux/drivers/spi/spi-mpc52xx.c

## Purpose
`spi-mpc52xx.c` is the driver for the dedicated non-PSC MPC5200 SPI controller. It implements its own queued message engine and finite-state machine using IRQs when available or scheduled-work polling otherwise.

## Important APIs/data structures
- `struct mpc52xx_spi` stores the SPI host, MMIO base, two IRQs, bus frequency, statistics, pending message queue, spinlock, work item, current message/transfer buffers, FSM state, and optional GPIO CS array.
- FSM states are idle, transfer, and wait, represented by function pointers returning `FSM_STOP`, `FSM_POLL`, or `FSM_CONTINUE`.
- `mpc52xx_spi_transfer()` is the SPI controller `transfer` callback and queues asynchronous messages.
- `mpc52xx_spi_fsm_process()` advances the state machine from IRQ or workqueue context.

## Control flow
Probe maps registers, initializes the hardware in master mode, checks for mode fault, allocates the SPI host, parses optional IRQs and GPIO chip selects, initializes queue/work/lock, requests IRQs if both are present, falls back to polled mode otherwise, and registers the controller. Submitted messages are queued and work is scheduled. The FSM idle state pops a message, programs mode and baud rate, selects the first transfer, and writes the first byte. The transfer state handles write collisions by retrying, handles mode faults as errors, stores received bytes, and writes the next byte until the transfer ends. The wait state enforces transfer delay, updates actual length, deasserts CS and completes the message or starts the next transfer.

## Dependencies
The driver depends on OF address/IRQ helpers, platform devices, GPIO descriptors, workqueues, spinlocks, timebase ticks, PowerPC I/O helpers, and SPI core. Source-visible module wiring uses `module_platform_driver(mpc52xx_spi_of_driver)` and `MODULE_DEVICE_TABLE(of, mpc52xx_spi_match)`.

## Integration points
The OF compatible is `fsl,mpc5200-spi`. It supports SPI CPOL, CPHA, LSB_FIRST, 8-bit words, optional GPIO chip selects, and legacy controller `transfer` rather than modern `transfer_one`.

## Risks
The custom queue/FSM must carefully coordinate IRQ and polling paths. There are no explicit transfer timeouts in the FSM. The mode-fault check can fail if board pin configuration is wrong. GPIO CS allocation is manual and must be unwound correctly. Write-collision retry behavior is hardware-specific.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, module metadata, and references to workqueue/polled fallback paths. Runtime signals include `using polled mode`, `registered MPC5200 SPI bus`, mode-fault errors, and successful queued SPI messages. Test both IRQ and polled operation if hardware/DT permits.
