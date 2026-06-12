# Research: sources/linux/drivers/ata/sata_qstor.c

## Purpose

`sata_qstor.c` is the libata low-level driver for Pacific Digital Corporation’s QStor four-port SATA controller. It implements a hybrid model where ordinary taskfile-style operations can run through direct MMIO/SFF access, while DMA data commands are submitted through a packet format consumed by the controller. The file is responsible for port setup, coherent packet/PRD allocation, channel resets, interrupt demultiplexing across packet and MMIO modes, and the basic libata error-handling hooks needed for this hardware.

## Important APIs And Data Structures

- `struct qs_port_priv` is the core per-port state. It stores the coherent packet buffer (`pkt`), its DMA address (`pkt_dma`), and the current execution mode (`qs_state_mmio` or `qs_state_pkt`).
- `qs_ata_ops` is the driver’s `ata_port_operations` table. It inherits from `ata_sff_port_ops` and overrides command preparation, issue, freeze/thaw, prereset, SCR access, port start, and host stop.
- `qs_fill_sg()` converts libata scatterlists into the controller’s 16-byte PRD entries written after the command packet block.
- `qs_qc_prep()` builds the packet-mode buffer for ATA DMA commands, including host control block, device control block, scatter-gather metadata, and an ATA FIS image created by `ata_tf_to_fis()`.
- `qs_qc_issue()` routes DMA commands into packet mode and all other commands back through `ata_sff_qc_issue()`.
- `qs_intr()` is the top-level IRQ handler and combines packet FIFO completion handling (`qs_intr_pkt()`) with MMIO/SFF interrupt handling (`qs_intr_mmio()`).

Key constants define:

- register layout for global and per-channel MMIO windows,
- packet header bit meanings,
- FIFO tuning register locations,
- DMA buffer sizes and packet block sizing.

## Control Flow

Probe and initialization flow:

1. `qs_ata_init_one()` allocates a four-port `ata_host`, enables the PCI device, confirms BAR 4 is memory-mapped, and maps it with `pcim_iomap_regions()`.
2. `qs_set_dma_masks()` reads hardware bus information from `QS_HID_HPHY` and picks a 32-bit or 64-bit DMA mask based on whether the bridge exposes a 64-bit path.
3. For each port, `qs_ata_setup_port()` binds libata taskfile, control, and SCR addresses to the channel’s MMIO window.
4. `qs_host_init()` globally resets the chip, resets every channel, enables PHY detection, programs FIFO thresholds and CPB sizing, and finally re-enables host interrupts.
5. `ata_host_activate()` registers the host with the shared interrupt handler `qs_intr()`.

Per-port bring-up flow:

1. `qs_port_start()` allocates `struct qs_port_priv` and a coherent DMA buffer large enough to hold both the command packet block and the PRD array.
2. It sets the port into MMIO/register mode with `qs_enter_reg_mode()`.
3. It programs the channel’s CPB base-address registers so later packet submissions can be launched by the controller.

Command flow:

1. `qs_qc_prep()` forces the port into register mode first.
2. For DMA ATA commands, it fills the PRD table with `qs_fill_sg()`, computes host and device control flags from taskfile write direction and LBA48 state, writes the packet header structures, records the PRD DMA pointer, and serializes the ATA command as a FIS.
3. `qs_qc_issue()` switches the port-private mode flag. DMA commands move to `qs_state_pkt` and launch through `qs_packet_start()`, which clears channel errors, flushes memory writes with `wmb()`, and writes `QS_CCF_RUN_PKT` to the channel command FIFO register.
4. Non-DMA commands stay in `qs_state_mmio` and use standard libata SFF issuance.

Interrupt and recovery flow:

1. `qs_intr()` runs under the host lock and combines packet-mode and register-mode processing.
2. `qs_intr_pkt()` drains the host status FIFO until it becomes empty. For valid entries it extracts host status, device status, and port number, checks that the port is in packet mode, retrieves the active queued command, and completes or escalates based on the packet completion code.
3. `qs_do_or_die()` maps the returned ATA status to an `err_mask`. Device-only errors trigger `ata_port_abort()`, while more serious failures freeze the port.
4. `qs_intr_mmio()` handles non-packet commands with `ata_sff_port_intr()`. If no queued command exists, it still acknowledges the device status because the hardware can emit spurious interrupts when switching modes.
5. `qs_prereset()` and `qs_error_handler()` reset channel logic and then delegate to libata SFF recovery helpers.

## Dependencies

- PCI, coherent DMA, and MMIO infrastructure from the kernel core.
- libata SFF helpers such as `ata_sff_qc_issue()`, `ata_sff_port_intr()`, `ata_sff_prereset()`, and `ata_sff_error_handler()`.
- SATA SCR helpers are implemented locally but use libata link structures and register-number conventions.
- SCSI host integration is provided through a standard `scsi_host_template` with `ATA_BASE_SHT(DRV_NAME)`.

## Integration Points

- The driver integrates with libata through a single SATA-only `ata_port_info` entry describing four QStor ports.
- The hardware-specific packet engine is hidden behind libata’s `qc_prep` and `qc_issue` callbacks, so upper layers still see normal queued-command semantics.
- Error information is exported to libata EH using `ata_eh_info`, `ata_port_abort()`, and `ata_port_freeze()`.
- DMA capability depends on the bridge/bus width detected at runtime, which is reflected into the kernel DMA mapping layer through `dma_set_mask_and_coherent()`.

## Risks

- The driver has two execution modes per port, tracked only by `qs_port_priv::state`. Losing sync between software mode and hardware mode would mis-handle completions or send commands through the wrong path.
- Packet completion decoding is sparse. `qs_intr_pkt()` meaningfully handles only a small subset of host status codes and otherwise leaves unexpected cases largely untreated.
- The interrupt path explicitly acknowledges that spurious interrupts occur during mode transitions. That makes interrupt-accounting bugs easy to hide.
- ATAPI DMA is declared unsupported, and `qs_qc_issue()` `BUG()`s on `ATAPI_PROT_DMA`, so future changes must keep the higher layers from routing unsupported protocols into packet mode.
- The PRD builder writes mixed 64-bit addresses and 32-bit lengths into a raw byte buffer using manual pointer arithmetic, which is error-prone if the controller format assumptions change.

## Test/Build Signals

- The file builds as a PCI libata driver registered via `module_pci_driver(qs_ata_pci_driver)`.
- Runtime validation should cover both MMIO/SFF commands and packet-mode ATA DMA, because the interrupt logic treats them separately.
- Good field signals are successful DMA transfers, absence of spurious mode-switch errors, correct reset/reprobe behavior after `qs_prereset()`, and stable operation across both 32-bit and 64-bit DMA mask selections.
- Failure indicators include repeated host FIFO packet status anomalies, inability to return to register mode after packet execution, and freezes triggered from `qs_do_or_die()` or `qs_error_handler()`.
