# Research: sources/linux/drivers/i2c/busses/i2c-uniphier.c

## Purpose
`i2c-uniphier.c` drives the non-FIFO UniPhier I2C controller. It performs byte-at-a-time interrupt-completed transfers, programs clock timing, and exposes generic I2C plus SMBus emulation.

## Important APIs/Data Structures
`struct uniphier_i2c_priv` holds the completion, adapter, MMIO base, clock, repeated busy counter, and clock cycle count. Register definitions cover TX/RX data, status bits for arbitration lost/no-ACK/bus-not-busy, bus reset, and bus status monitor.

## Control Flow
`uniphier_i2c_probe()` maps MMIO, obtains IRQ and clock, validates `clock-frequency`, initializes the adapter and recovery hooks, calls `uniphier_i2c_hw_init()`, requests IRQ, then calls `i2c_add_adapter()`. Each byte transfer writes `DTRM` with IRQ enable and waits for the edge-triggered interrupt. TX and RX helpers send address phases, data bytes, and STOP as needed.

## Dependencies
The driver depends on the platform bus, OF compatible `socionext,uniphier-i2c`, clock framework, I2C core, IRQ completions, and generic SCL recovery.

## Integration Points
`uniphier_i2c_algo` plugs into the I2C core. The bus recovery structure uses controller reset/SCL/SDA monitor hooks. System sleep callbacks disable the clock and re-run hardware init on resume.

## Risks
The IRQ handler intentionally only completes and avoids register access because the hardware uses edge-triggered interrupts; moving status handling into the handler could miss edges. Timeouts are treated as fatal and trigger bus recovery. A busy bus only triggers recovery after repeated observations.

## Test/Build Signals
Probe failures identify missing resources, invalid frequency, disabled clocks, and IRQ request failures. Runtime validation should exercise address NAK (`-ENXIO`), arbitration lost (`-EAGAIN`), transfer timeout/recovery, and STOP failure recovery.
