# Research: sources/linux/drivers/i2c/busses/i2c-qup.c

## Purpose

This file implements the older Qualcomm QUP I2C controller driver. It supports QUP v1 and v2 tag formats, FIFO/block programmed I/O, optional BAM DMA for v2, runtime PM, interconnect bandwidth voting, ACPI and OF matching, and an SCL-frequency module override.

## Important APIs and Data Structures

`struct qup_i2c_dev` owns controller MMIO, clocks, interconnect path, adapter, FIFO/block sizes, transfer timeout, active message state, bus/core error latches, v2 DMA state, completion, and function pointers for version-specific FIFO/tag operations. `struct qup_i2c_block` tracks per-block transfer splitting, tag lengths, FIFO packing state, current data pointers, and RX/TX completion flags. `struct qup_i2c_bam` and `struct qup_i2c_tag` hold BAM DMA scatterlists, channels, and tag buffers.

The algorithms are `qup_i2c_algo` for v1 and `qup_i2c_algo_v2` for v2. Both advertise `I2C_FUNC_I2C` plus SMBus emulation without SMBus quick. Adapter quirks reject zero-length messages; v1 also caps reads at 256 bytes.

## Control Flow

Probe reads the target SCL frequency from the module parameter, device property, or default. It selects v1 or v2 by compatible string, configures adapter algorithm/quirks, optionally requests DMA resources for v2, maps MMIO, gets IRQ, obtains clocks or ACPI source clock, resets the QUP core, requests an initially disabled IRQ, reads hardware FIFO/block sizes, selects version-specific FIFO/tag functions, computes clock-control fields and transfer timeout, enables runtime PM, and registers the adapter.

The shared interrupt handler latches bus and QUP errors, clears status bits, services output and input service flags, and completes transfers when MX input/output done or DMA-related completion occurs. For v1 transfers, `qup_i2c_xfer()` resets the core, configures the mini core, processes each message with `qup_i2c_read_one()` or `qup_i2c_write_one()`, waits for completion, checks bus idle, and resets between messages.

For v2, `qup_i2c_determine_mode_v2()` chooses BAM DMA when total length exceeds FIFO capacity and buffers are DMA-suitable; otherwise it chooses FIFO or block mode per direction. `qup_i2c_xfer_v2_msg()` splits messages into QUP-sized blocks, generates v2 tags, handles SMBus block-read length discovery, and calls `qup_i2c_conf_xfer_v2()` for each block. BAM mode builds scatter-gather descriptors for tags and data, schedules TX and optional RX DMA, appends EOT/flush tags, waits for completion, and flushes on error.

## Dependencies

The driver depends on platform devices, OF/ACPI properties, clocks, interconnects, runtime PM, IRQs, DMA engine/scatterlists, DMA pools/mapping, MMIO, and the Linux I2C core. DMA operation requires `tx` and `rx` channels; ACPI v2 skips DMA setup.

## Integration Points

OF compatibles include `qcom,i2c-qup-v1.1.1`, `qcom,i2c-qup-v2.1.1`, and `qcom,i2c-qup-v2.2.1`; ACPI ID is `QCOM8010`. Device properties include `clock-frequency` and, for ACPI, `src-clock-hz`. Runtime PM gates core/interface clocks and interconnect bandwidth. The `scl_freq` module parameter overrides firmware-provided bus speed.

## Risks

QUP state transitions are timing-sensitive and return generic I/O errors when state validity polling fails. DMA mode has substantial scatterlist/tag accounting and must avoid vmalloc buffers. SMBus block read is handled with a two-phase v2 path that mutates `msg->len` temporarily. Removal disables clocks before `i2c_del_adapter()`, so in-flight users must already be quiesced by adapter deletion ordering. Clock-frequency calculations reject unsupported rates above fast-mode plus.

## Test and Build Signals

Build should cover OF, ACPI, DMA engine, scatterlist mapping, interconnect, clocks, runtime PM, and both v1/v2 code paths. Runtime validation should exercise v1 FIFO reads/writes, v2 FIFO/block mode, v2 BAM DMA mode, SMBus block reads, NACK-to-`-ENXIO` mapping, QUP core errors, timeout/reset/flush handling, SCL override, PM suspend/resume, and fallback when DMA channels are unavailable.
