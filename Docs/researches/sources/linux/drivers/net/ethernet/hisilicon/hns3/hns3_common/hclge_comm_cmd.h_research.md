# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_cmd.h

## Purpose
`hclge_comm_cmd.h` defines the shared HNS3 firmware command queue interface. It provides command descriptor flags, firmware opcodes, command queue register offsets, capability bit mappings, descriptor and ring structures, MMIO helper wrappers, and prototypes for the command implementation.

## Important APIs/data structures
- `enum hclge_opcode_type` enumerates firmware command opcodes for generic control, stats, register dumps, MAC, PTP, pause/PFC, scheduler, packet buffer, TQP, RSS, VLAN, flow director, mailbox, LED, NCL, IMP, SFP, RAS, WOL, and PHY operations.
- `struct hclge_desc` is the 24-byte firmware command descriptor with opcode, flags, return value, reserved field, and six 32-bit data words.
- `struct hclge_comm_cmq_ring` stores coherent descriptor memory, DMA address, PCI device, software indices, descriptor count, ring type, and lock.
- `struct hclge_comm_cmq` groups CSQ/CRQ rings, transmit timeout, last status, and optional trace operations.
- `struct hclge_comm_hw` is the common MMIO/command state object shared by PF/VF code.
- `struct hclge_comm_query_version_cmd` and `struct hclge_comm_firmware_compat_cmd` define descriptor payloads for version/capability and firmware compatibility commands.
- Inline helpers `hclge_comm_write_reg()`, `hclge_comm_read_reg()`, `hclge_comm_write_dev()`, and `hclge_comm_read_dev()` abstract MMIO access through `io_base`.

## Control flow
This header has no runtime control flow, but its constants define how callers construct command descriptors and how `hclge_comm_cmd.c` programs hardware. A caller selects an opcode, calls `hclge_comm_cmd_setup_basic_desc()`, fills `desc.data` with the matching payload structure, and submits it with `hclge_comm_cmd_send()`. Queue lifecycle is driven by `hclge_comm_cmd_queue_init()`, `hclge_comm_cmd_init()`, and `hclge_comm_cmd_uninit()`.

## Dependencies
The header includes Linux integer types and `hnae3.h`. It relies on kernel MMIO functions (`readl`, `writel`), endian types, spinlocks, DMA addresses, PCI devices, and generic bit macros supplied through included kernel headers.

## Integration points
- `hclge_comm_cmd.c` implements all declared command queue APIs and uses all register offsets and command-state definitions.
- `hclge_comm_rss.c` uses RSS-related opcodes and descriptor helpers from this header.
- `hclge_comm_tqp_stats.c` uses TQP query opcodes and descriptor helpers.
- PF/VF-specific HNS3 code outside this subset can share the same opcode namespace and `struct hclge_comm_hw` for firmware interaction.

## Risks
- Opcode values must match firmware definitions. A wrong value can send a valid-looking command to the wrong firmware handler.
- Descriptor payload structures are tightly coupled to firmware layout and must preserve size, endian annotations, and reserved bytes.
- MMIO helpers assume `io_base` is valid and mapped; queue init/probe ordering must establish that before use.
- Capability bit names appear in both firmware and local capability domains; translation must use the correct enum.

## Test/build signals
- Compile-time validation catches missing types, prototype mismatches, and enum names used by callers.
- Runtime validation is indirect through successful firmware version queries, RSS programming, stats collection, and debug/register command execution.
- Any edit to opcodes or descriptor layouts should be tested on command-heavy paths because normal build tests cannot verify firmware protocol compatibility.
