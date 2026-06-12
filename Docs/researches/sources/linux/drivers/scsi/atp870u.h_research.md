# Research: sources/linux/drivers/scsi/atp870u.h

## Purpose

`atp870u.h` defines the constants and controller-private state used by the ACARD/ARTOP ATP870U SCSI driver. It is the shared contract between the driver's probe/initialization, command queueing, interrupt, and DMA programming paths.

## Important APIs/Data Structures

- Queue and transfer limits include `MAX_CDB`, `MAX_SENSE`, `qcnt`, `ATP870U_SCATTER`, `MAX_ADAPTER`, `MAX_SCSI_ID`, and `ATP870U_MAX_SECTORS`.
- Device IDs `ATP885_DEVID`, `ATP880_DEVID1`, and `ATP880_DEVID2` drive chip-family detection in `atp870u.c`.
- `struct atp_unit` is the central per-adapter state. It stores base, I/O, and PCI register windows; per-channel command/interrupt state; host IDs; active/wide/ultra/async maps; per-channel queue pointers; per-target transfer and PRD state; and links to `Scsi_Host` and `pci_dev`.
- Nested `struct atp_id` holds per-channel/per-target transfer state: direction, device speed/type, transfer lengths, PRD virtual/bus addresses, current PRD cursor, and current SCSI command.

## Control Flow

The header does not implement control flow, but its layout determines the driver's runtime state transitions. Probe zeroes and initializes `struct atp_unit`, allocates each target's PRD table, and populates register windows. Queueing stores commands in `quereq[channel][slot]`, command dispatch moves them into `id[channel][target].curr_req`, and interrupts update `tran_len`, `last_len`, queue indexes, and active maps.

## Dependencies

The header includes `linux/types.h` and `linux/kdev_t.h` and relies on forward-visible kernel types such as `dma_addr_t`, `struct scsi_cmnd`, `struct Scsi_Host`, and `struct pci_dev` through inclusion by `atp870u.c`.

## Integration Points

`struct atp_unit` is embedded in SCSI host private storage via `scsi_host_alloc()`. It also carries the PCI device pointer needed for coherent DMA allocation/free and the SCSI host pointer needed by remove and interrupt paths. Its PRD table fields are the integration point between SCSI scatter-gather requests and adapter DMA descriptors.

## Risks

- `qcnt` is a lowercase macro and part of queue arithmetic; changing it affects ring wrap behavior and `can_queue`.
- The fixed two-channel and sixteen-target arrays are aligned with supported hardware, but they assume callers validate channel and target indexes.
- `prd_table` is typed as `unsigned char *`, so descriptor layout is implicit in the C file rather than strongly typed here.
- The header exposes the entire mutable adapter state; invariants are enforced only by driver discipline.

## Test/Build Signals

Build confidence comes from compiling `atp870u.c` against this header on architectures with port I/O and PCI SCSI enabled. Runtime confidence comes from probe initialization verifying all PRD tables, correct max ID/channel values for each chip family, and stable command queue/interrupt behavior under concurrent target I/O.
