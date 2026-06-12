# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_pm4_opcodes.h

## Purpose
This header defines PM4 type-3 IT opcode values and packet type constants used by KFD packet builders. It is the shared opcode vocabulary for VI and GFX9+ packet-manager implementations.

## Important APIs/Data Structures
- `enum it_opcode_type` lists PM4 opcodes, including general command processor packets and KFD scheduler-specific opcodes.
- KFD packet-manager users primarily consume `IT_SET_RESOURCES`, `IT_MAP_PROCESS`, `IT_MAP_QUEUES`, `IT_UNMAP_QUEUES`, `IT_QUERY_STATUS`, `IT_RUN_LIST`, `IT_RELEASE_MEM`, and `IT_WRITE_DATA`.
- `PM4_TYPE_0`, `PM4_TYPE_2`, and `PM4_TYPE_3` define packet type IDs. `pm_build_pm4_header()` uses `PM4_TYPE_3`.

## Control Flow
The header has no runtime control flow. Packet builders pass enum values into `pm_build_pm4_header()`, which places the opcode into the PM4 type-3 header before the packet is submitted on the HIQ.

## Dependencies
This file is self-contained aside from standard C enum support. It is included by `kfd_packet_manager_vi.c` and `kfd_packet_manager_v9.c` together with the matching PM4 structure headers.

## Integration Points
The packet-manager implementations use these opcodes when constructing packets for DQM scheduling operations. The values must match CP/MEC/MES firmware definitions. The generic packet manager does not inspect opcodes itself; it delegates opcode selection to ASIC-specific builders.

## Risks
Opcode values are firmware ABI constants. Any incorrect value routes a packet to the wrong CP command or makes firmware reject it. Because the enum includes many non-KFD graphics/compute opcodes, maintainers should avoid assuming every listed opcode is currently used by KFD. Adding new packet builders should use the existing enum rather than hard-coded numeric opcodes.

## Test/Build Signals
Build validation is simple inclusion by both packet-manager source files. Runtime validation is indirect: successful set-resources, process mapping, queue mapping/unmapping, runlist submission, query-status fences, release-mem, and write-data dequeue wait programming demonstrate that the opcodes match firmware expectations. Packet dumps from debugfs can confirm opcode fields in generated PM4 headers.
