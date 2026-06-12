# Research: sources/linux/drivers/spi/spi-bcm-qspi.c

## Purpose
This file is the common Broadcom QSPI controller core for BRCMSTB, NSP, NS2, Cygnus, and related SoCs. It supports MSPI command-slot transfers, optional BSPI accelerated flash reads, SoC-specific interrupt controllers, suspend/resume, and exported probe/remove entry points used by wrapper platform drivers.

## Important APIs/Data Structures
The exported APIs are `bcm_qspi_probe`, `bcm_qspi_remove`, and `bcm_qspi_pm_ops`. `struct bcm_qspi` owns the platform device, SPI host, clock, register bases for MSPI/BSPI/chip-select blocks, optional `struct bcm_qspi_soc_intc`, transfer cursor, cached parameters, BSPI read state, interrupt completions, and revision flags. Supporting structures include `struct bcm_qspi_parms`, `struct bcm_xfer_mode`, `struct qspi_trans`, `struct bcm_qspi_irq`, and `struct bcm_qspi_dev_id`. SPI integration uses `bcm_qspi_setup`, `bcm_qspi_transfer_one`, `bcm_qspi_cleanup`, and `bcm_qspi_mem_ops`.

## Control Flow
`bcm_qspi_probe` validates OF match data, allocates the SPI host, maps MSPI plus optional BSPI and chip-select resources, configures optional SoC interrupt callbacks, enables the clock, reads revisions, disables stale hardware state, requests either separate L2 interrupts or a muxed L1 interrupt, initializes hardware, and registers the controller. MSPI transfers use `write_to_hw` to fill up to 16 CDRAM/TXRAM slots, start the queue, wait for `mspi_done`, then `read_from_hw` drains RXRAM and advances the transfer cursor. `spi-mem` reads go through `bcm_qspi_exec_mem_op`, which selects BSPI for aligned flash reads when available, otherwise falls back to MSPI command plus read transfers. BSPI reads configure flex or strap-override mode, start RAF reads in chunks, and collect data in BSPI interrupt handlers.

## Dependencies
The file depends on Linux clock, interrupt, I/O, platform, OF, SPI, SPI NOR opcode definitions, completion, and sysfs/device helpers. The shared interrupt masks, endian accessors, SoC interrupt callback interface, and exported prototypes come from `spi-bcm-qspi.h`. It also relies on the SPI core's `spi_mem` operation model and on platform resources named `hif_mspi` or `mspi`, `bspi`, and `cs_reg`.

## Integration Points
SoC-specific drivers call `bcm_qspi_probe(pdev, soc_intc)` with either a NULL interrupt controller or custom interrupt ack/mask/status callbacks. Device tree compatible data selects revision behavior and SPCR3 system-clock support. SPI devices use regular queued transfers, while flash drivers use `spi-mem` reads. Optional chip-select MMIO allows the driver to select external CS lines when GPIO descriptors are not used.

## Risks
The driver multiplexes two hardware paths with different constraints: BSPI only handles aligned read operations and older BSPI v3 cannot handle 4-byte addresses, while MSPI has only 16 CDRAM slots per submission. Endianness differs for BSPI v3 RAF data. The BSPI interrupt path completes based on both FIFO draining and status masks; stale `bspi_rf_op` state or missed SoC interrupt masking can hang reads. Parameter caching and clock divisor calculation depend on revision flags, so wrong OF match data can misclock transfers.

## Test/Build Signals
Build signals include exported-symbol resolution for wrapper drivers, valid OF match table compilation, and no missing definitions from `spi-bcm-qspi.h`. Runtime signals include registered IRQ count greater than zero, successful MSPI loopback-style transfers at several word widths, `spi-mem` reads selecting BSPI only for supported aligned reads, timeout-free `mspi_done` and `bspi_done` completions, and correct suspend/resume restoration of chip select and BSPI strap settings.
