# Research: sources/linux/drivers/net/ethernet/fungible/funcore/fun_hci.h

## Purpose
Defines the Fungible host-controller interface wire format used by core and Ethernet code to issue admin commands and parse responses. It provides opcodes, resource IDs, flags, request/response structures, completion metadata, and initializer macros for queue, bind, RSS, port, and device-management operations.

## Important APIs/Data Structures
- Common request/response headers such as `struct fun_admin_req_common`, `struct fun_admin_rsp_common`, and `struct fun_cqe_info` define command length, opcode, return status, CID, flags, and CQ metadata.
- Admin operation enums identify resources such as EPCQ, EPSQ, bind, port, RSS, and software upgrade.
- Queue creation request/response structures and macros initialize SQ/CQ/RQ creation commands consumed by `fun_queue.c`.
- Bind, generic destroy, resource count, data operation, RSS, Ethernet port, and statistics definitions are consumed by `fun_dev.c` and `funeth` headers.

## Control Flow
The header has no runtime flow. Its initializer macros are used to build big-endian admin requests before submission. Completion structures are later interpreted by CQ processing and admin callbacks.

## Dependencies
Relies on Linux integer/endian types and compile-time packing/alignment assumptions. It is included by `fun_dev.h`, `fun_queue.h`, and `funeth.h`, making it the local protocol foundation for all listed Fungible files.

## Integration Points
`fun_dev.c` uses common request headers, resource count, generic destroy, bind, and invalid-handle definitions. `fun_queue.c` uses EPCQ/EPSQ create request macros, RQ buffer structures, CQE info, and data-operation response flags. `funeth.h` uses Ethernet-specific hash, RSS, and port capability definitions.

## Risks
This is an ABI contract with device firmware; endian annotations, bitfield positions, structure sizes, and `len8` values must match hardware exactly. Because many requests are constructed through macros, a macro drift can silently corrupt multiple admin commands. Consumers often copy command payloads by `len8 * 8`, so malformed lengths can cause truncation or oversize checks to fire.

## Test/Build Signals
Build should catch missing enum/struct users in core and Ethernet files. Runtime signals include successful admin queue creation, resource count queries, queue creation responses, bind/destroy commands, and Ethernet feature commands returning expected HCI status codes.
