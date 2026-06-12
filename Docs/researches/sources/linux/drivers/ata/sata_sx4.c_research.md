# Research: sources/linux/drivers/ata/sata_sx4.c

## Purpose

`sata_sx4.c` is the libata driver for the Promise PDC20621 "SX4" controller. This hardware is unusual because it stages command/data movement through onboard DIMM memory and a host-DMA engine instead of using the simpler BMDMA model. The driver therefore implements DIMM discovery/programming, packet construction, queued HDMA sequencing, and controller-specific recovery.

## Important APIs And Data Structures

- `struct pdc_port_priv` stores per-port coherent packet memory; `struct pdc_host_priv` stores the host-wide queued HDMA state.
- `pdc_20621_ops` supplies custom `qc_prep`, `qc_issue`, `port_start`, error handling, freeze/thaw, internal-command cleanup, and ATAPI DMA policy.
- `pdc20621_dma_prep()` and `pdc20621_nodata_prep()` build DIMM-resident command packets and scatter/gather tables.
- `pdc20621_push_hdma()`, `pdc20621_pop_hdma()`, and `pdc20621_packet_start()` manage the two-stage host-DMA plus ATA-command pipeline.
- `pdc20621_host_intr()` interprets the multi-stage completion model differently for read, write, and no-data commands.
- DIMM and controller initialization live in `pdc20621_detect_dimm()`, `pdc20621_prog_dimm0()`, `pdc20621_prog_dimm_global()`, `pdc20621_dimm_init()`, and `pdc_20621_init()`.
- `dimm_test` is a module parameter that enables a verbose memory test during startup.

## Control Flow

1. `pdc_sata_init_one()` allocates a four-port host plus host-private HDMA state, enables the PCI device, maps the MMIO and DIMM BARs, sets per-port register windows, enables DMA, runs DIMM initialization/programming, resets the host-DMA engine, and activates the host.
2. `pdc_port_start()` allocates coherent packet space for each port.
3. For DMA or no-data commands, `pdc20621_qc_prep()` constructs controller-specific packets in DIMM memory, and `pdc20621_qc_issue()` starts the staged execution sequence via `pdc20621_packet_start()`.
4. `pdc20621_interrupt()` decodes sequence-complete bits from the controller and routes them to `pdc20621_host_intr()`, which advances multi-step read/write flows and completes the libata QC only after both HDMA and ATA portions finish.
5. Error recovery uses `pdc_reset_port()`, `pdc_softreset()`, `pdc_error_handler()`, and `pdc_post_internal_cmd()` to force the hardware back into a known state.

## Dependencies

- Depends on libata SFF helpers but replaces most of the data path with Promise-specific packet and DMA logic.
- Uses PCI MMIO, coherent DMA, and low-level I2C-like register access to read DIMM SPD data.
- Relies on onboard SDRAM being present and correctly programmed before normal I/O can proceed.

## Integration Points

- Integrates with libata as a four-port PCI host but with highly custom command execution semantics.
- The startup path depends on DIMM SPD contents and controller memory programming, making physical hardware configuration part of the software contract.
- ATAPI DMA permission is restricted by `pdc_check_atapi_dma()`, affecting how upper layers issue packet commands.

## Risks

- This is a highly stateful driver with staged command execution; bugs can leave the ATA engine and HDMA queue out of sync.
- DIMM programming and ECC initialization failures block all subsequent I/O.
- The driver contains several hard-coded assumptions, including chip index 0 and controller-specific window/page programming.
- Concurrency around the queued HDMA ring in `struct pdc_host_priv` is critical and easy to break with refactors.

## Test/Build Signals

- Built as the Promise SX4 SATA PCI driver under `drivers/ata`.
- Strong validation requires real hardware coverage for DIMM detection, DMA read/write, no-data commands, reset recovery, and ATAPI behavior.
- Boot logs around DIMM size/speed, optional `dimm_test`, and controller initialization are the main bring-up signals before any ATA device probing begins.
