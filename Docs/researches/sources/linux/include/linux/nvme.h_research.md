# Research: sources/linux/include/linux/nvme.h

## Purpose
`nvme.h` is the central Linux definition header for NVMe controller registers, identify data, log pages, command formats, fabrics commands, authentication message layouts, completion entries, status codes, and small helper functions. It supplies wire and MMIO ABI structures used by PCI, RDMA, TCP, FC, loop, host, and target code.

## Important APIs/Data Structures
- Register constants and bitfield macros cover CAP, CC, CSTS, CMB, PMR, doorbells, controller configuration, and version encoding.
- Identify structures include `nvme_id_ctrl`, `nvme_id_ns`, command-set independent namespace data, ZNS identify data, NVM identify data, LBA formats, namespace descriptors, and controller capabilities.
- Log structures cover SMART, firmware slots, effects, ANA, endurance, rotational media, FDP, reservation, and zone reports.
- Command structures include common, read/write, DSM, write zeroes, zone management, identify, features, queue creation/deletion, abort, firmware, format, log page, directive, fabrics connect/property/auth, and `union nvme_command`.
- Completion and status definitions include `struct nvme_completion`, `NVME_SC_*`, `NVME_SCT_*`, retry/status bits, and opcode string helpers.

## Control Flow
Drivers build a concrete command structure inside `union nvme_command`, submit it to an admin, I/O, or fabrics queue, then interpret `struct nvme_completion` and status fields. Fabrics commands use opcode `nvme_fabrics_command` and a fabrics type to dispatch connect, property, and authentication operations. Helpers such as `nvme_is_fabrics()`, `nvme_is_write()`, and opcode string functions centralize common interpretation.

## Dependencies
The header depends on `linux/bits.h`, `linux/types.h`, and `linux/uuid.h`. Transport-specific headers include it to embed `struct nvme_command` or `struct nvme_completion` in their protocol units.

## Integration Points
Every Linux NVMe transport and the NVMe target stack use this header as the shared protocol contract. Block-layer request setup, admin command handling, discovery log parsing, namespace identification, authentication, persistent reservations, zoned storage, and tracing all integrate with these definitions.

## Risks
This file is protocol ABI: structure packing, endian annotations, reserved fields, and constant values must match the NVMe specifications. Some helper behavior is intentionally heuristic, such as `nvme_is_write()` using opcode parity for non-fabrics commands. Trace string helpers depend on verbose-error configuration and must have safe fallback strings.

## Test/Build Signals
Build signals include all transports compiling against the same command and completion layouts. Runtime and unit-style tests should verify identify/log structure sizes, endian conversion, opcode/status decoding, fabrics connect/auth payloads, ZNS and FDP command layouts, completion interpretation, and interop with real or emulated NVMe controllers.
