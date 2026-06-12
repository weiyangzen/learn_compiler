# Research: sources/linux/include/uapi/linux/qrtr.h

## Purpose
Defines the AF_QIPCRTR/QRTR socket address and control-packet ABI for Qualcomm IPC Router communication.

## Important APIs/Data Structures
`struct sockaddr_qrtr` carries family, node, and port. `QRTR_NODE_BCAST`, `QRTR_PORT_CTRL`, `enum qrtr_pkt_type`, and `struct qrtr_ctrl_pkt` define control messages for hello, bye, new/del server, resume tx, and exit flows.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `sockaddr_qrtr`, `qrtr_ctrl_pkt`. Representative enums: `qrtr_pkt_type`. Representative macros: `_LINUX_QRTR_H`, `QRTR_NODE_BCAST`, `QRTR_PORT_CTRL`.

## Control Flow
Userspace binds or sends to QRTR node/port addresses; control packets announce nodes and services or manage transport state through the control port.

## Dependencies
Includes `linux/socket.h` and `linux/types.h`. Direct includes: `linux/socket.h`, `linux/types.h`. Include guard: `_LINUX_QRTR_H`.

## Integration Points
Used by Qualcomm modem/service discovery tools, QRTR transports, remote processor communication stacks, and AF_QIPCRTR socket users.

## Risks
Node/port broadcast values and control packet layout are wire-visible. Unions in the control packet require correct type-based interpretation and endian handling.

## Test/Build Signals
Signals include QRTR userspace compile tests, socket bind/send/receive tests, service announcement tests, and control-packet decode tests with malformed lengths.
