# Research: sources/linux/drivers/spi/spi-qcom-qspi.c

## Purpose

This file implements a Qualcomm QSPI controller driver for regular half-duplex SPI transfers and SPI-mem size adjustment. It supports PIO transfers for small operations and DMA descriptor-chain transfers for larger DMA-mapped operations, with runtime PM, OPP-based clock scaling, and interconnect bandwidth voting.

## Important APIs/data structures

- `struct qspi_cmd_desc` is the hardware DMA command descriptor containing data address, next descriptor, direction, multi-IO mode, fragment flag, and transfer length.
- `struct qspi_xfer` tracks the current half-duplex transfer buffer, remaining bytes, bus width, direction, and whether this transfer is the final transfer in the current SPI message.
- `struct qcom_qspi` stores MMIO base, device, clocks, current transfer state, DMA descriptor pool/state, interconnect path, last speed, and IRQ lock.
- SPI hooks include `qcom_qspi_prepare_message()`, `qcom_qspi_transfer_one()`, `qcom_qspi_handle_err()`, and `qcom_qspi_can_dma()`.
- SPI-mem hook `qcom_qspi_adjust_op_size()` rounds DMA reads down to a 4-byte multiple when needed.

## Control flow

Probe allocates a SPI host, maps registers, gets `"core"` and `"iface"` clocks, obtains an interconnect path named `"qspi-config"`, requests the IRQ, sets a 32-bit DMA mask, fills controller capabilities, adds optional OPP data, creates a DMA descriptor pool, enables runtime PM, and registers the controller.

For each message, `qcom_qspi_prepare_message()` selects chip select, encodes SPI mode and delay fields, enables feedback clock/pin hold settings, and disables DMA initially. `qcom_qspi_transfer_one()` sets the speed with OPP and ICC votes, fills current transfer state from TX or RX buffer, then chooses DMA if SG entries are present. DMA setup validates SG count, address alignment, and read length alignment, allocates descriptor-chain entries, and kicks the first descriptor. If DMA is not usable, the driver configures PIO interrupts and starts a PIO transfer.

The IRQ handler acknowledges enabled status bits, services PIO reads/writes through FIFO helpers, logs hardware errors, finalizes PIO transfers when remaining bytes hit zero, and frees descriptor pool entries on `DMA_CHAIN_DONE` before finalizing DMA transfers.

Runtime suspend drops OPP rate, disables clocks, disables ICC, and selects sleep pinctrl; resume reverses this and restores the last speed-derived OPP rate.

## Dependencies

The driver depends on platform resources, MMIO access, IRQs, DMA pools/mapping, SPI core and SPI-mem ops, clocks, OPP framework, interconnect framework, runtime/system PM, pinctrl PM states, and OF matching. DMA operation is enabled only when an `"iommus"` property is present and the SPI core supplies mapped SG lists.

## Integration points

- Registered as platform driver `"qcom_qspi"` matched by `"qcom,qspi-v1"`.
- Exposes a half-duplex SPI controller with dual/quad TX/RX mode bits and two native chip selects.
- Uses SPI controller `mem_ops` only for operation-size adjustment; actual SPI-mem execution still flows through normal SPI transfer handling.
- Uses ICC bandwidth votes and OPP clock rates to scale hardware for requested SPI speed.

## Risks

- DMA descriptors are manually allocated/freed and protected by a spinlock; error handling must clear remnants to avoid descriptor leaks.
- DMA read lengths must be 4-byte aligned to avoid memory clobber, causing fallback or adjusted SPI-mem operation sizes.
- PIO interrupt handling uses shared `xfer.rem_bytes` state; concurrency is serialized by the lock.
- Core clock must run at four times the transfer clock in normal operation.
- If no IOMMU property exists, DMA is not advertised even though the descriptor pool is created.

## Test/build signals

Build requires Qualcomm platform dependencies, SPI, DMA, OPP, ICC, and PM APIs. Runtime signals include successful ICC path setup, IRQ request, DMA mask setup, controller registration, successful PIO and DMA transfer finalization, no descriptor-remnant errors, and clean runtime suspend/resume cycles.
