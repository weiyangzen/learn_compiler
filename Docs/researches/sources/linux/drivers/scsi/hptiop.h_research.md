# Research: sources/linux/drivers/scsi/hptiop.h

## Purpose
`hptiop.h` is the private hardware interface and driver-state header for the HighPoint RocketRAID 3xxx/4xxx SCSI driver. It defines memory-mapped register layouts, queue bits, firmware message and request formats, result codes, request wrappers, per-command private data, HBA state, ioctl context, and the adapter operation table used by `hptiop.c`.

## Important APIs/Data Structures
Hardware register layouts are split by adapter family. `struct hpt_iopmu_itl` describes Intel-based IOP message unit registers. `struct hpt_iopmu_mv` and `struct hpt_iopmv_regs` describe Marvell queue and interrupt registers. `struct hpt_iopmu_mvfrey`, `struct mvfrey_inlist_entry`, and `struct mvfrey_outlist_entry` describe MVFrey list-based communication.

Queue and interrupt constants include empty queue markers, host-address flags, result/size bits, inbound and outbound message/postqueue interrupt bits, MV queue lengths, MVFrey pointer toggle bits, and CPU/F0 doorbell message bits.

Firmware messages are enumerated by `enum hpt_iopmu_message`, including NOP, reset, flush, shutdown, background-task control, reset communication, and device register/unregister/revalidate notifications.

The common firmware request format is `struct hpt_iop_request_header`, with flags, type, result, and context fields. Request payloads include `struct hpt_iop_request_get_config`, `struct hpt_iop_request_set_config`, `struct hpt_iop_request_block_command`, `struct hpt_iop_request_scsi_command`, and `struct hpt_iop_request_ioctl_command`. `struct hpt_iopsg` is the firmware scatter-gather element.

Driver request bookkeeping is `struct hptiop_request`, which links free-list requests to a DMA-backed request buffer, shifted physical address, SCSI command pointer, and index. Per-command private state is `struct hpt_cmd_priv`, accessed through `HPT_SCP(scp)`.

The main HBA object is `struct hptiop_hba`. It stores the selected `struct hptiop_adapter_ops`, family-specific mapped register and DMA-memory state, SCSI host and PCI device pointers, firmware configuration limits, request free list, coherent DMA allocation arrays, reset counters, and wait queues.

`struct hptiop_adapter_ops` is the family abstraction used by the implementation. It defines callbacks for readiness, internal memory allocation/free, BAR mapping/unmapping, interrupt control, get/set configuration, interrupt dispatch, message posting, request posting, DMA bit mask, communication reset, and host physical-address tagging.

## Control Flow
The header itself has no executable flow, but it defines the state and message flow used by `hptiop.c`. Probe selects an `hptiop_adapter_ops` instance, maps the family-specific register layout into the corresponding `hptiop_hba.u.*` union member, retrieves configuration through `hpt_iop_request_get_config`, sends `hpt_iop_request_set_config`, and initializes request objects.

Command flow uses `struct hpt_iop_request_scsi_command` plus `struct hpt_iopsg` entries. The driver wraps each DMA request in `struct hptiop_request`, posts it through the family-specific `post_req`, and later decodes completion context/result bits to find the original request index.

Message flow uses `enum hpt_iopmu_message` values posted through `post_msg`, with completion indicated either by outbound messages, request context updates, or family-specific completion queues.

MVFrey flow uses in-list and out-list DMA structures plus a shadow consumer pointer. Intel and Marvell flows use queue words with different flag encodings.

## Dependencies
This header relies on Linux kernel integer/endian types, DMA address types, MMIO annotations, SCSI command structures, SCSI host structures, wait queues, atomics, and PCI device definitions supplied by the implementation includes in `hptiop.c`.

It is consumed directly by `sources/linux/drivers/scsi/hptiop.c`, which provides all callback implementations and instantiates the operation tables.

## Integration Points
The firmware ABI integration points are request headers, result codes, request types, scatter-gather descriptors, config/set-config layouts, and queue/message constants. These must match the controller firmware for all supported hardware families.

The SCSI integration point is `struct hpt_cmd_priv` plus `HPT_SCP`, which gives the queue and completion paths per-command DMA mapping state. `struct hptiop_request.scp` ties an outstanding firmware request back to the SCSI command completed by the interrupt path.

The PCI/hardware integration point is the family-specific union inside `struct hptiop_hba`, which lets one driver binary support register-queue, memory-queue, and MVFrey list protocols through the same high-level SCSI path.

The operation table is the contract between generic driver flow and hardware-family-specific behavior.

## Risks
Several structures mirror MMIO or DMA firmware layouts. Field size, packing, endian annotations, and address-shift assumptions must not be changed casually.

The header intentionally stores physical addresses in shifted or flagged forms, such as `req_shifted_phy` and host physical-address bits. Mistakes in shifting or flag composition can cause firmware to DMA the wrong memory.

`HPTIOP_MAX_REQUESTS` bounds both the request array and coherent allocation tracking arrays. Firmware-reported max requests are clamped in the implementation; any future increase requires auditing all index encodings, especially tags that store request indices in low bits.

The adapter union in `struct hptiop_hba` is active only for the selected family. Code must never read a different family member after selecting one operation table.

Debug logging is compiled out through `dprintk` by default, so diagnosis can require rebuilding with the alternate macro enabled.

## Test/Build Signals
Build signals include successful compilation of `hptiop.c` using all declared structures, no missing forward declarations for SCSI/PCI/DMA types, and no warnings around endian fields in request and register structures.

Runtime signals include correct firmware configuration reads, successful set-config requests, accurate SG DMA addresses with `host_phy_flag`, correct completion tag-to-request lookup, stable reset wait queues, and clean allocation/free of family-specific internal memory.

Family coverage should include Intel queue register handling, Marvell circular queue handling, and MVFrey list/pointer handling because each uses different constants and different fields of `struct hptiop_hba`.
