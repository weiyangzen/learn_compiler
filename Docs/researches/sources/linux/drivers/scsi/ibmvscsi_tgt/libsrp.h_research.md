# Research: sources/linux/drivers/scsi/ibmvscsi_tgt/libsrp.h

## Purpose

This header defines the private SRP helper interface used by the IBM virtual SCSI target module. It contains VIOSRP CRQ status/format enums, SRP task-management constants, SRP target queue structures, IU entry layout, the RDMA callback type, and helper prototypes implemented in `libsrp.c`.

## Important APIs and Data Structures

- `enum srp_valid`, `enum srp_format`, `enum srp_init_msg`, `enum srp_trans_event`, and `enum srp_status` define CRQ valid fields, payload formats, initialization messages, transport events, and in-CRQ statuses.
- `enum srp_mad_version`, `enum srp_os_type`, and `enum srp_task_attributes` describe MAD metadata and SRP task attributes used during negotiation and command submission.
- Task-management response constants map SRP task response codes.
- `struct srp_buf` pairs a DMA address with a coherent buffer pointer.
- `struct srp_queue` wraps an allocated item pool, a `kfifo` of free entries, and a lock.
- `struct srp_target` stores the owning device, command queue, IU size, IU free queue, receive ring, and transport-private `ldata`.
- `struct iu_entry` tracks one received IU: owning target, list linkage, remote token, flags, buffer, and IU length.
- `srp_rdma_t` abstracts transport data movement for `srp_transfer_data()`.
- Public helpers include target allocation/free, IU get/put, descriptor transfer, data-length calculation, descriptor table parsing, and `srp_cmd_direction()`.

## Control Flow

The header defines the allocation and transfer contract. A target driver allocates an `srp_target`, receives remote IUs into `iu_entry` buffers, then calls descriptor helpers to determine direction and length or to perform data transfer through the supplied RDMA callback. Completed IUs are returned to the free queue with `srp_iu_put()`.

## Dependencies

The header depends on Linux list and kfifo APIs and `<scsi/srp.h>` protocol definitions. It forward-declares `struct ibmvscsis_cmd` so the callback type and transfer prototype can reference target command objects without including the full target header.

## Integration Points

- `ibmvscsi_tgt.c` consumes this API for SRP IU pool management and data transfer.
- `libsrp.c` implements the declarations and uses `struct ibmvscsis_cmd` fields after including the target header.
- `srp_cmd_direction()` maps SRP buffer-format nibbles to Linux DMA direction, creating the common direction convention used by command parsing and transfer.

## Risks

- The enum values must match VIOSRP/SRP protocol expectations because CRQ dispatch depends directly on numeric values.
- `srp_cmd_direction()` treats a nonzero data-out format nibble as `DMA_TO_DEVICE`, otherwise `DMA_FROM_DEVICE`; callers must separately handle no-data cases when needed.
- The `srp_target` queue fields are generic, but the implementation is tailored to the IBM target driver's command lifecycle.

## Test and Build Signals

- Compilation of `libsrp.c` and `ibmvscsi_tgt.c` validates the header contract.
- Runtime tests should verify that CRQ valid/format constants dispatch init, transport event, MAD, message-in-CRQ, and SRP payloads correctly.
- Data-path testing should include command descriptors that exercise `srp_cmd_direction()`, `srp_get_desc_table()`, and `srp_transfer_data()` for both read and write traffic.
