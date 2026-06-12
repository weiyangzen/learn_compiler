# Research: sources/linux/drivers/media/rc/ir-hix5hd2.c

## Purpose
This platform driver supports the HiSilicon hix5hd2/hi3796cv300 IR receiver in raw mode. It configures the hardware FIFO and converts symbol timing words into rc-core raw pulse/space events.

## Important APIs/Data Structures
`struct hix5hd2_ir_priv` stores IRQ, MMIO base, device, `rc_dev`, optional syscon regmap, clock, clock rate, and SoC data. Important functions include `hix5hd2_ir_probe()`, `hix5hd2_ir_remove()`, `hix5hd2_ir_open()`, `hix5hd2_ir_close()`, `hix5hd2_ir_config()`, `hix5hd2_ir_rx_interrupt()`, and PM suspend/resume callbacks. `struct hix5hd2_soc_data` captures clock-control register and extra-enable flag.

## Control Flow
Probe matches SoC data, maps registers, gets IRQ/clock, registers an `RC_DRIVER_IR_RAW` device, and requests the IRQ. Opening the rc-device enables the clock and configures raw mode. The IRQ handler handles overflow by draining FIFO and notifying rc-core, then handles received/timeout symbols by reading low/high durations, storing pulse and space events, setting idle for max-width symbols, clearing interrupt bits, and flushing the software raw FIFO.

## Dependencies
It depends on platform device APIs, OF matching, regmap/syscon for some clock control paths, common clock APIs, IRQ handling, MMIO, and rc-core raw APIs.

## Integration Points
Device-tree compatible strings select `hix5hd2_data` or `hi3796cv300_data`. rc-core receives raw events with 10 us resolution and all software decoders enabled. Optional `linux,rc-map-name` chooses the keymap.

## Risks
Register bitfield expressions rely on C operator precedence and must remain correct for frequency/width fields. Clock control has two paths, regmap and clock API, and suspend/resume toggles both. Overflow handling must drain FIFO before clearing hardware state as noted in comments.

## Test/Build Signals
Signals include OF probe, clock enable/config success, interrupt receive and timeout handling, overflow reporting, rc-core software decode, open/close clock gating, and suspend/resume recovery.
