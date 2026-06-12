# Research: sources/linux/drivers/scsi/mvumi.h

## Purpose
Defines the firmware protocol, hardware register abstraction, command/list formats, handshake pages, resource tracking, device tracking, and host adapter state for the Marvell UMI SCSI driver.

## Important APIs/Data Structures
Key protocol structures are `struct mvumi_hw_regs`, `struct mvumi_dyn_list_entry`, `struct mvumi_msg_frame`, `struct mvumi_rsp_frame`, `struct mvumi_hs_header`, and handshake page structs `mvumi_hs_page1` through `mvumi_hs_page4`. Runtime structures are `struct mvumi_hba`, `struct mvumi_cmd`, `struct mvumi_cmd_priv`, `struct mvumi_tag`, `struct mvumi_res`, `struct mvumi_device`, `struct mvumi_ob_data`, and `struct mvumi_instance_template`. Important macros define PCI IDs, firmware states, doorbell bits, CDB/event opcodes, command flags, SG descriptor formats, handshake signatures/states/statuses, and capability bits such as compact SG, PRD-in-host, dynamic-source inbound entries, and new I/O-depth encoding.

## Control Flow
This header supplies the data model consumed by `mvumi.c`. Probe fills `struct mvumi_hba`, selects an `mvumi_instance_template`, maps `struct mvumi_hw_regs` pointers, exchanges `mvumi_hs_*` pages with firmware, allocates `mvumi_res` memory blocks, then queues `mvumi_cmd` objects whose `mvumi_msg_frame` payloads are referenced by inbound list entries. Completion reads `mvumi_rsp_frame` objects from outbound buffers and uses the tag stack and `tag_cmd` array to locate the original command.

## Dependencies
The definitions depend on Linux list heads, SCSI command private storage, wait queues, PCI devices, atomics, mutexes, task structs, DMA addresses, and SCSI constants available through the including C file. The header also declares `extern struct timezone sys_tz`, which `mvumi.c` uses when building handshake host-time data.

## Integration Points
The SCSI mid-layer integration point is `struct mvumi_cmd_priv`, accessed through `mvumi_priv()` and sized by the host template in `mvumi.c`. Firmware integration points are the exact command frame, response frame, SG descriptor, event, and handshake layouts. Hardware integration is abstracted by `struct mvumi_hw_regs` plus `struct mvumi_instance_template`, allowing the same driver logic to support the two Marvell PCI device families with different register offsets and list-pointer semantics.

## Risks
The header encodes many packed or bitfield-adjacent hardware protocol assumptions without explicit endianness annotations on every field, so changes must preserve firmware ABI layout. Compact and normal SG descriptors have different sizes, and the `sgd_*` macros mutate pointers based on negotiated capability; mismatched capability bits can corrupt frame payloads. `struct mvumi_hba` owns many related lists and counters whose locking rules are implemented in `mvumi.c`, not expressed in the type system. `mvumi_tag` stack helpers assume balanced allocation/release and valid `size/top` invariants.

## Test/Build Signals
Build signals include successful compilation of `mvumi.c` with `cmd_size = sizeof(struct mvumi_cmd_priv)` and no struct layout or macro type errors. Runtime validation should confirm handshake page checksums and sizes, correct compact versus normal SGL generation, dynamic-source versus copied inbound-list modes, tag-stack bounds, event buffer parsing, and register template selection for both supported PCI IDs.
