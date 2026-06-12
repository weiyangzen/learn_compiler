# Research: sources/linux/drivers/i2c/busses/i2c-riic.c

## Purpose
This file implements the Renesas RIIC I2C controller driver. The controller exposes many interrupt sources, and the driver chains transmit-empty, transmit-ended, receive-ready, NACK, and STOP interrupts into a message-level state machine.

## Important APIs/Data Structures
`struct riic_dev` stores the MMIO base, active buffer/message, remaining byte count, error state, last-message marker, SoC register/IRQ description, completion, adapter, clock, reset controller, and parsed timings. `struct riic_of_data` supplies register offsets, IRQ layout, and fast-mode-plus capability. `struct riic_irq_desc` maps platform IRQ resources to handlers. `riic_algo` provides I2C and SMBus-emulation functionality through `.xfer`.

## Control Flow
`riic_i2c_probe()` maps registers, gets clock/reset resources, requests each SoC-described IRQ, initializes the adapter and bus recovery data, parses firmware timings, enables runtime PM, initializes hardware timing registers, and registers the adapter. `riic_xfer()` resumes the device, waits for bus idle or recovery, clears status, then iterates messages. It starts each message with START or repeated START and waits on `msg_done`. `riic_tdre_isr()` sends the address and write bytes or switches reads to receive interrupts. `riic_rdrf_isr()` performs the dummy read, programs ACK/NACK behavior, reads bytes, and emits STOP for the last read. `riic_tend_isr()` handles NACK and write completion. STOP handling clears status/interrupt enable registers and completes the transfer.

## Dependencies
The file uses Linux I2C core APIs, completions, platform resources, OF match data, clock/reset APIs, runtime PM, polling helpers, and generic SCL bus recovery. Register access is byte-oriented through SoC-specific offset tables.

## Integration Points
OF compatibles select RZ/A, RZ/V2H, and RZ/T2H layouts and IRQ schemes. The adapter registers with `i2c_add_adapter()`, advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`, and supplies `i2c_bus_recovery_info`. System sleep callbacks coordinate runtime PM, reset assertion/deassertion, hardware reinitialization, and adapter suspend/resume marking.

## Risks
Interrupt ordering is subtle: comments note races around receive ACK/NACK timing and required ordering between STOP and ACKBT updates. The timing calculation assumes default filter/sync settings and rejects speeds above SoC capability. Bus-free checks must inspect both BBSY and physical SDA/SCL levels. Suspend keeps the controller awake until noirq to support dependent devices, so PM sequencing regressions can affect resume-critical I2C clients.

## Test/Build Signals
Build binding is through `module_platform_driver(riic_i2c_driver)` and `MODULE_DEVICE_TABLE(of, riic_i2c_dt_ids)`. Probe logs the registered bus speed. Useful tests include write, read, repeated-start combined transfers, SMBus quick-length edge cases, NACK mapping to `-ENXIO`, timeout mapping to `-ETIMEDOUT`, bus recovery when lines are held, variant IRQ layouts, fast-mode-plus timing, and suspend/resume reinitialization.
