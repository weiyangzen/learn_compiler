# Research: sources/linux/drivers/ata/sata_sil.c

## Purpose

`sata_sil.c` is the libata PCI low-level driver for first-generation Silicon Image SATA controllers such as the SiI 3112, 3512, and 3114. It supplies controller-specific DMA control, SCR access, interrupt handling, controller errata workarounds, and device-quirk handling on top of the generic libata BMDMA stack.

## Important APIs And Data Structures

- `sil_pci_tbl` maps supported PCI IDs to board variants including `sil_3112_no_sata_irq`.
- `sil_port_info[]` encodes per-board flags such as `SIL_FLAG_NO_SATA_IRQ`, `SIL_FLAG_RERR_ON_DMA_ACT`, and `SIL_FLAG_MOD15WRITE`.
- `sil_ops` overrides generic BMDMA operations with `sil_bmdma_setup()`, `sil_bmdma_start()`, `sil_bmdma_stop()`, `sil_qc_prep()`, `sil_freeze()`, `sil_thaw()`, `sil_set_mode()`, and SCR helpers.
- `sil_fill_sg()` writes the controller's PRD table, while `sil_qc_prep()` gates that logic on `ATA_QCFLAG_DMAMAP`.
- `sil_dev_config()` applies post-identify drive quirks, including the Seagate mod15write workaround and Maxtor UDMA5 limit.
- `sil_host_intr()` and `sil_interrupt()` implement the host-side interrupt state machine and blend standard BMDMA completion with SATA IRQ/SError handling.
- `sil_init_controller()` programs FIFO arbitration, errata workarounds, and the four-port interrupt-steering bit.

## Control Flow

1. `sil_init_one()` selects the board profile, adjusts flags for known broken poweroff firmware, allocates the libata host, enables and maps BAR5, sets up each port's taskfile/BMDMA/SCR addresses, initializes controller registers, and activates the host.
2. During identify and mode setup, `sil_set_mode()` wraps `ata_set_mode()` and then pushes the resulting per-device transfer mode summary into the controller's `xfer_mode` register.
3. For DMA commands, libata calls `sil_qc_prep()` to build PRDs, `sil_bmdma_setup()` to load the PRD base and issue the command, and `sil_bmdma_start()` to start DMA via the controller's secondary DMA register.
4. `sil_interrupt()` scans all active ports, filters unsupported SATA IRQ bits on buggy variants, and passes status to `sil_host_intr()`.
5. `sil_host_intr()` clears SError when needed, validates HSM state, stops DMA on completion, acknowledges BMDMA IRQs, and advances libata's SFF HSM or freezes the port on protocol failure.
6. PM resume re-runs `sil_init_controller()` before `ata_host_resume()` so cached hardware settings are restored.

## Dependencies

- Depends on PCI and libata BMDMA/SFF infrastructure, including `ata_bmdma32_port_ops`.
- Uses DMI matching to detect systems where poweroff spindown must be disabled.
- Uses standard libata helpers for HSM progression, error handling, and host activation.
- Depends on controller-specific MMIO register offsets described by the internal `sil_port[]` table.

## Integration Points

- Integrates as a PCI `module_pci_driver`, with libata exposing the resulting ATA/SATA devices to the SCSI layer.
- Board flags influence both interrupt behavior and drive-policy workarounds, so PCI ID selection is an important integration contract.
- The `slow_down` module parameter exposes a user-visible workaround path that changes max sectors globally for affected devices.

## Risks

- Interrupt handling mixes SATA SError events and classic BMDMA completion state; HSM mistakes here can freeze otherwise healthy ports.
- Several code paths encode hardware errata and conservative drive quirks, so cleanup refactors can easily remove behavior users still depend on.
- 32-bit DMA address truncation is explicit in PRD building, so assumptions about wider DMA capability would be incorrect.
- The board variant with no working SATA IRQ path depends on masking the right bits and still completing requests through BMDMA signaling.

## Test/Build Signals

- Built as a PCI SATA controller driver in `drivers/ata`.
- Useful runtime signals include successful mode programming, absence of repeated freezes, and quirk messages for affected Seagate or Maxtor drives.
- Validation should cover 2-port and 4-port boards, suspend/resume, and the `slow_down=1` path because those materially change command behavior.
