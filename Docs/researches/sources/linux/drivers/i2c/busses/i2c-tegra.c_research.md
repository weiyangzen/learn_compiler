# Research: sources/linux/drivers/i2c/busses/i2c-tegra.c

## Purpose
This file implements the main NVIDIA Tegra MMIO I2C controller driver across many SoC generations and variants. It supports packet-mode master transfers, PIO and DMA data movement, atomic polling transfers, bus clear recovery, multi-master mode, high-speed mode on newer hardware, DVC/VI register-layout variants, runtime PM, and OF/ACPI matching.

## Important APIs and Data Structures
`struct tegra_i2c_regs` describes per-variant register offsets. `struct tegra_i2c_hw_feature` captures SoC capabilities: continue transfers, per-packet completion IRQs, config-load register, clock divisors, multi-master, SLCG override, MST FIFO, master reset, quirks, bus clear, DMA type, timing values, HS support, mutex support, variant type, and register map. `struct tegra_i2c_dev` stores device/adapter state, clocks, base address, controller ID, IRQ, message state, DMA state, timing, and runtime flags.

The adapter algorithm provides `.xfer`, `.xfer_atomic`, and `.functionality`. Adapter quirks limit message sizes and reject zero-length messages. Hardware feature tables cover Tegra20 through Tegra410 plus DVC and VI variants.

## Control Flow
Probe allocates state, gets match data, maps registers, requests an IRQ with `IRQ_NOAUTOEN`, parses firmware timings and multi-master mode, prepares clocks, initializes optional DMA, enables runtime PM, initializes hardware, fills the adapter, attaches bus recovery when supported, and registers a numbered adapter.

Hardware initialization resets the controller, performs DVC or VI-specific setup, enables packet mode/new master FSM, programs interrupt mask, selects timing parameters by requested bus frequency, sets divisors and interface timing registers, configures HS timing where supported, sets the divider clock rate, configures slave-NACK defaults on normal variants, flushes FIFOs, enables clock-gating override when needed, and waits for config load.

Transfers resume runtime PM, acquire the optional hardware mutex, and call `tegra_i2c_xfer_msg` for each message. Each message flushes FIFOs, chooses PIO or DMA based on aligned transfer size and atomic mode, configures FIFO triggers and DMA slave settings, pushes packet headers with address/flags/end-state, fills TX data or starts RX DMA, unmasks relevant interrupts, waits for DMA/message completions, masks interrupts, and runs error recovery. The ISR handles NACK, arbitration loss, bus-clear completion, PIO RX/TX FIFO service, packet completion, DMA termination on error, and message completion. SMBus block read with `I2C_M_RECV_LEN` performs a first one-byte continue transfer, validates the count, adjusts length, then reads the rest.

## Dependencies
The driver depends on platform/OF/ACPI, I2C core, clock/reset/runtime PM, pinctrl PM states, DMAengine, DMA coherent allocation, IRQ/completion APIs, MMIO, and firmware timing parsing. It matches many `nvidia,tegra*-i2c` compatibles and ACPI IDs `NVDA0101`, `NVDA0201`, `NVDA0301`, and `NVDA2017`.

## Integration Points
The driver integrates with I2C bus recovery via hardware bus clear, runtime and noirq system PM, optional hardware SW mutex shared with other firmware/VMs, APB or GPC DMA controllers, SoC-specific clock names, ACPI companion propagation, and I2C adapter quirks. It advertises protocol mangling, 10-bit addressing, and, on hardware with continue-transfer support, no-start and SMBus read-block support.

## Risks
The driver spans many hardware variants, so feature-table mistakes can misprogram timings, FIFO layout, DMA capability, or recovery support. PIO/DMA paths share message state and must synchronize DMA and packet completion in the right order, especially because read and write DMA completion ordering differs. `tegra_i2c_xfer` returns immediately on mutex-lock failure without a runtime PM put, which is a code path worth auditing. Atomic mode disables DMA and uses polling, so PM and pinctrl constraints matter. VI has a documented TX FIFO write workaround; bypassing it can hang writes. Bus recovery returns `-EAGAIN` after a successful bus clear to trigger retry semantics.

## Test and Build Signals
Build coverage should include OF and ACPI tables, DMA-enabled and DMA-disabled configurations, Tegra20/DVC/VI/newer MST FIFO feature sets, and PM. Runtime tests should cover PIO and DMA reads/writes, repeated-start and no-start sequences, SMBus block reads, 10-bit addressing, NACK and arbitration loss handling, bus clear recovery, timeout reset, atomic transfers, multi-master mutex acquisition/release, suspend/resume/runtime PM, and register/timing behavior on each supported SoC generation.
