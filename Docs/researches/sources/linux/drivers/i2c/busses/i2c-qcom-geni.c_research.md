# Research: sources/linux/drivers/i2c/busses/i2c-qcom-geni.c

## Purpose

This file implements the I2C controller driver for Qualcomm GENI-based QUP serial engines. It supports FIFO/SE-DMA style transfers, GPI DMA mode when FIFO is disabled, runtime power management, interconnect bandwidth voting, ACPI and OF matching, and a master-hub variant with no DMA support.

## Important APIs and Data Structures

`struct geni_i2c_dev` is the main device state: embedded `struct geni_se`, IRQ, adapter, transfer completion, current message, FIFO counters, clock selection, DMA channels, GPI mode flags, multi-descriptor transfer tracking, and PM state. `struct geni_i2c_clk_fld` maps supported output frequencies to GENI clock divider and SCL counter values for 19.2 MHz and 32 MHz source clocks. `struct geni_i2c_desc` supplies per-compatible quirks such as core clock presence, DDR interconnect name, DMA support, and fallback TX FIFO depth.

The I2C algorithm is `geni_i2c_algo`, with `.xfer = geni_i2c_xfer` and functionality excluding SMBus quick from SMBus emulation.

## Control Flow

Probe maps the serial engine, reads match data, obtains optional core and mandatory SE clocks, reads `clock-frequency`, maps it to supported timing fields, requests the IRQ with `IRQF_NO_AUTOEN`, obtains interconnect paths, powers resources on, verifies or loads I2C firmware, detects whether FIFO is disabled, and chooses GPI DMA or FIFO mode. FIFO mode initializes packing and watermark settings; GPI mode requests TX/RX DMA channels. Probe then powers resources back down, enables runtime PM, and registers the adapter.

Each transfer takes a runtime PM reference, configures SCL counters, and dispatches to either `geni_i2c_fifo_xfer()` or `geni_i2c_gpi_xfer()`. FIFO transfers process messages one at a time, using STOP stretch between messages and either `geni_i2c_rx_one_msg()` or `geni_i2c_tx_one_msg()`. Those functions select DMA when a DMA-safe buffer is available unless DMA is disabled, otherwise use FIFO interrupts, wait for completion, abort on timeout, and clean up DMA buffers/FSM state.

GPI transfers configure `gpi_i2c_config`, schedule TX and optional RX DMA descriptors, support an optimized multi-descriptor path for all-write multi-message transfers, wait for DMA callbacks, and unmap buffers. The IRQ handler decodes GENI and DMA interrupt status, maps hardware errors to Linux errnos, services FIFO RX/TX watermarks, clears IRQs, and completes command/DMA events.

## Dependencies

The driver depends on Qualcomm GENI serial-engine helpers, DMA engine and Qualcomm GPI DMA config, clocks, interconnects, runtime PM, ACPI/OF matching, spinlocks, completions, and the I2C DMA-safe-buffer helpers.

## Integration Points

OF compatibles are `qcom,geni-i2c` and `qcom,geni-i2c-master-hub`; ACPI IDs include `QCOM0220` and `QCOM0411`. The parent device supplies the GENI wrapper. Device properties provide `clock-frequency`; DMA channels are named `tx` and `rx`. Runtime PM enables/disables IRQs, clocks, serial-engine resources, and interconnect paths around transfers.

## Risks

Only exact clock frequencies in the timing maps are accepted. GPI multi-descriptor transfer logic is complex and only optimized for write-only batches; read messages disable that path. Timeout recovery depends on abort completion or DMA FSM reset completion. Probe has several hardware-mode branches where FIFO depth, firmware protocol, DMA channel availability, and interconnect configuration must agree with the platform description.

## Test and Build Signals

Build should cover GENI SE helpers, GPI DMA headers, DMA engine, ACPI, OF, clocks, interconnect, and PM. Runtime validation should include FIFO reads/writes, DMA-safe-buffer paths, GPI DMA read/write and write-only multi-message paths, NACK/protocol/arbitration errors, command timeout aborts, runtime suspend/resume, shutdown adapter suspension, and both normal and master-hub compatibles.
