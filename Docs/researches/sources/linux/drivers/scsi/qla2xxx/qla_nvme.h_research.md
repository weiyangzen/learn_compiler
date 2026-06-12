# Research: sources/linux/drivers/scsi/qla2xxx/qla_nvme.h

## Purpose
`qla_nvme.h` defines the qla2xxx FC-NVMe interface contract: queue defaults, private request wrappers, qla remote-port private data, FC-NVMe command IOCB layout, LS4 pass-through request layout, unsolicited LS receive layout, and public prototypes implemented by `qla_nvme.c`.

## Important APIs/Data Structures
- Queue and sizing constants: `MIN_NVME_HW_QUEUES`, `DEF_NVME_HW_QUEUES`, `Q2T_NVME_NUM_TAGS`, `QLA_MAX_FC_SEGMENTS`, and unsolicited LS payload offset/length constants.
- `struct nvme_private` stores the qla SRB pointer, NVMe-FC LS descriptor, work items, completion status, and command lock for transport request private storage.
- `struct qla_nvme_rport` stores the backing qla `fc_port` and most recent unsolicited context pointer for NVMe-FC remote-port private storage.
- `struct cmd_nvme` is the firmware command IOCB for FC-NVMe FCP I/O, including handle, N_Port handle, DSD counts, response and command IU DMA addresses, byte count, destination port ID, VP index, and first payload DSD.
- `struct pt_ls4_request` is the firmware pass-through LS4 IOCB for FC-NVMe LS originator, responder, reject, and exchange-terminate flows.
- `struct pt_ls4_rx_unsol` describes an unsolicited received FC-NVMe LS IOCB passed up by firmware.
- Exported prototypes include HBA/remote registration, deletion, LS4 IOCB handling, and async GFF_ID completion hooks.

## Control Flow
The header has no runtime control flow, but it defines how `qla_nvme.c` and firmware exchange state. NVMe-FC FCP requests are converted into `COMMAND_NVME` IOCBs using `cmd_nvme` and its control flags. Link-service requests and responses are converted into `PT_LS4_REQUEST` IOCBs, where `CF_LS4_SHIFT` encodes originator/responder/terminate role. Firmware delivers unsolicited LS requests as `PT_LS4_UNSOL` packets, and the implementation uses the embedded source/destination IDs, exchange address, N_Port handle, OX/RX IDs, and first payload bytes to route the packet to NVMe-FC.

## Dependencies
- Includes FC frame/ELS UAPI headers and `linux/nvme-fc-driver.h` for transport-facing types and constants.
- Includes `qla_def.h` for qla host, hardware, fcport, and SRB definitions, and `qla_dsd.h` for DSD descriptors.
- Uses common qla request-ring concepts such as handles, VP indices, N_Port handles, and continuation DSDs.

## Integration Points
- `qla_nvme.c` consumes this file for all FC-NVMe IOCB construction, unsolicited LS parsing, and transport private state.
- Other qla2xxx modules can call the prototypes to register/delete NVMe capabilities as FC discovery state changes.
- Firmware integration is direct: changing `cmd_nvme`, `pt_ls4_request`, or `pt_ls4_rx_unsol` layout changes the wire format read and written by adapter firmware.
- NVMe-FC transport integration is represented by `nvme_private` and `qla_nvme_rport`, whose sizes are advertised in the transport template.

## Risks
- Hardware ABI layout is the main risk. Packed DMA addresses, endian annotations, reserved fields, and control-bit positions must match firmware.
- Queue defaults and maximum segment constants must remain compatible with qla request ring capacity and NVMe-FC transport expectations.
- The unsolicited LS first-packet constants assume firmware packet layout; incorrect offsets can corrupt LS parsing or reject valid packets.
- Forward declarations hide type ownership, so lifecycle assumptions must be checked in implementation files.

## Test/Build Signals
- Build signals include successful compilation with NVMe-FC enabled and disabled, plus sparse/endian checking for `__le16`, `__le32`, and packed 64-bit fields.
- Runtime validation should exercise FC-NVMe command IOCBs, LS4 originator/responder/terminate requests, unsolicited LS receive parsing, queue count selection, and remote-port private data setup.
