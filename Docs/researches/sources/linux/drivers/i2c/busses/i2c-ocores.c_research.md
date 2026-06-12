# Research: sources/linux/drivers/i2c/busses/i2c-ocores.c

## Purpose
`i2c-ocores.c` is the OpenCores I2C controller driver, including GRLIB and SiFive variants. It supports interrupt-driven and polling transfers, multiple register widths/endian modes, platform data and device-tree configuration, suspend/resume, and atomic transfer support.

## Important APIs/Data Structures
`struct ocores_i2c` holds the MMIO or I/O-port base, register shift and width, flags, wait queue, adapter, current message pointer, position, remaining message count, state, process spinlock, clock data, and function pointers for register access. State constants track start, write, read, done, and error states.

Key functions are `ocores_process()`, `ocores_isr()`, `ocores_process_polling()`, `ocores_xfer_core()`, `ocores_init()`, `ocores_i2c_of_probe()`, `ocores_i2c_probe()`, and PM callbacks. Register accessor variants handle 8/16/32-bit little endian, 16/32-bit big endian, and GRLIB's merged prescaler registers.

## Control Flow
Probe allocates state, maps memory or I/O resources, reads platform data or OF properties, chooses register accessor functions, determines whether interrupts are usable, requests an IRQ when appropriate, initializes prescalers and control registers, registers the adapter, and optionally creates platform-data-provided I2C devices.

Transfers start in `ocores_xfer_core()`, which enables or disables controller IRQs depending on normal or polling mode, initializes the active message state, writes the first address byte, and issues START. `ocores_process()` advances the state machine on each interrupt or poll event: it checks arbitration loss and NACK, reads received bytes, writes transmit bytes, starts subsequent messages unless `I2C_M_NOSTART` is set, and emits STOP on completion or error. Polling mode reuses the ISR path after waiting for TIP/BUSY changes.

## Dependencies
The driver depends on platform devices, optional OF, clocks, platform data from `linux/platform_data/i2c-ocores.h`, I2C core APIs, wait queues, spinlocks, I/O accessors, polling helpers, and noirq PM operations.

## Integration Points
OF compatibles include `opencores,i2c-ocores`, `aeroflexgaisler,i2cmst`, `sifive,fu540-c000-i2c`, and `sifive,i2c0`. OF properties include `reg-shift`, deprecated `regstep`, `reg-io-width`, `clock-frequency`, and `opencores,ip-clock-frequency`. The adapter exposes `.xfer` and `.xfer_atomic`, I2C plus SMBus emulation, and deprecated class probing.

## Risks
`ocores_algorithm` is a global mutable algorithm object; when a polling-only instance changes `.xfer`, that affects all instances using the same object. Broken IRQ handling for FU540 intentionally bypasses the DT IRQ and uses polling. Clock calculation rejects settings with more than 10 percent deviation, so clock property mistakes fail probe. The process lock prevents timeout and IRQ processing from racing, and changes there could reintroduce double STOP or stale state wakeups.

## Test/Build Signals
Build with OF and platform-data configurations, plus endian/register-width combinations. Runtime signals include adapter registration, successful interrupt and atomic polling transfers, GRLIB compatible access, FU540 polling mode, suspend/resume clock reinitialization, and timeout/NACK/arbitration-loss behavior producing clean STOP and `-EIO`/`-ETIMEDOUT` results.
