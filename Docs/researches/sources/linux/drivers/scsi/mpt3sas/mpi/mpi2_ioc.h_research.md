# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_ioc.h

## Purpose

`mpi2_ioc.h` defines the core IOC-facing MPI messages and event payloads for the `mpt3sas` controller family. It covers controller initialization, facts discovery, port facts/enabling, event subscription and acknowledgement, host-to-host messaging, firmware download/upload, power management, MPI v2.6 IO Unit Control, and MPI v2.6 MCTP passthrough.

## Important APIs/Data Structures

- `MPI2_IOC_INIT_REQUEST` and reply initialize the controller with host page size, MSI-X vector count, request frame size, reply queue depths, high address fields, queue base addresses, timestamp, and optional v2.6 configuration flags for NVMe SGL format and coredump.
- `MPI2_IOC_INIT_RDPQ_ARRAY_ENTRY` supports reply descriptor post queue array mode with a minimum queue depth constant.
- `MPI2_IOC_FACTS_REQUEST` and `MPI2_IOC_FACTS_REPLY` report controller versions, exception flags, product ID, capabilities, firmware version, request/reply sizing, target/enclosure limits, protocol flags, device-handle range, and SGE modifier metadata.
- `MPI2_PORT_FACTS_*` and `MPI2_PORT_ENABLE_*` describe and enable ports, including SAS physical/virtual and tri-mode port types.
- `MPI2_EVENT_NOTIFICATION_REQUEST`, `MPI2_EVENT_NOTIFICATION_REPLY`, and `MPI2_EVENT_ACK_*` implement event masking, variable event data delivery, and acknowledgement using `EventContext`.
- Event data structures cover logs, GPIO, temperature, host messages, power mode, active cable exceptions, SAS device/topology/discovery/PHY/enclosure events, Integrated RAID events, PCIe device/enumeration/topology/link events, and host-based discovery PHY descriptors.
- Firmware transfer structures include MPI v2.0 and v2.5 download/upload requests, transaction-context SGE layouts, image type constants, and upload/download replies.
- `MPI2_PWR_MGMT_CONTROL_*` models feature-specific power management commands.
- `MPI26_IOUNIT_CONTROL_*` replaces legacy SAS IO Unit Control for MPI v2.6 and later.
- `MPI26_MCTP_PASSTHROUGH_*` carries host-to-device and device-to-host MCTP payloads through separate SGLs.

## Control Flow

Typical controller bring-up starts by requesting IOC facts, allocating host request/reply queues according to the reported limits, then sending IOC init with queue addresses and negotiated parameters. Port facts and port enable messages establish operational ports. The driver posts an event notification request with masks, receives asynchronous event replies with event-specific payloads, and sends event acknowledgements only when `AckRequired` indicates they are needed. Firmware download/upload and power management are explicit request/reply flows. IO Unit Control and MCTP passthrough follow the same MPI command pattern but use operation or length fields to determine which subfields and SGLs are meaningful.

## Dependencies

The file depends on common MPI integer aliases, `MPI2_VERSION_UNION`, and multiple SGE unions such as `MPI2_MPI_SGE_UNION`, `MPI25_SGE_IO_UNION`, and related firmware transfer SGE definitions from the wider MPI header set. Comments reference constants from `mpi2_cnfg.h` for SAS PHY counters, link counters, firmware product IDs, and configuration-derived values. It also shares concepts with `mpi2_sas.h`, `mpi2_raid.h`, and `mpi2_pci.h` through event types and protocol capability bits.

## Integration Points

This header is the central integration point for the MPI subsystem. IOC facts gate whether consumers may use integrated RAID, NVMe/PCIe, event replay, RDPQ array mode, diagnostic buffers, coredump, SR-IOV, atomic requests, or MCTP passthrough. Event payloads feed topology, enclosure, RAID, PCIe, and power-management state machines in the driver. Firmware upload/download connects to maintenance and update tooling. The v2.6 IO Unit Control definitions supersede legacy SAS IO Unit Control from `mpi2_sas.h`, while PCIe events complement PCIe device info and NVMe encapsulation from `mpi2_pci.h`.

## Risks

- Many structures contain variable-length trailing arrays, including `EventData[]`, IR config elements, SAS PHY lists, PCIe port entries, and host data. Callers must validate count and length fields before indexing.
- The message layouts are firmware ABI contracts. Changing field types, alignment, or reserved fields can break DMA-visible command formats.
- Event masks and acknowledgements are stateful; failing to acknowledge required events can block further firmware progress, while acknowledging the wrong context can lose synchronization.
- IOC facts capability bits must be honored. Sending v2.6-only IO Unit Control, MCTP, NVMe SGL format, coredump, or PCIe operations to unsupported firmware is unsafe.
- Firmware update and clean/upload/download image type constants overlap privileged maintenance paths; incorrect image type or segment handling can leave firmware in a bad state.
- Power management parameters are feature-specific, so reusing fields across features without checking the selected feature produces invalid requests.

## Test/Build Signals

Build signals include successful compilation of all MPI message consumers and absence of structure layout regressions in any offset/size checks. Runtime validation should cover IOC facts negotiation, IOC init success, queue depth boundary handling, port enable success, event mask delivery, required event ack behavior, firmware upload/download reply status, power management replies, and v2.6 IO Unit Control or MCTP passthrough only when capabilities indicate support. Event parser tests should use short and long payloads to verify count and length validation for each flexible-array event type.
