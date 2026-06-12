# Research: sources/linux/drivers/scsi/bfa/bfi_ms.h

## Purpose
`bfi_ms.h` extends the base firmware interface with FC multi-service and initiator-mode message definitions. It covers IOCFC configuration, FAA, FC port, FCXP pass-through, unsolicited frames, lport login services, rport management, initiator-target nexus management, SCSI IO, task management, and MSI-X vector numbering.

## Important APIs/Data Structures
- IOCFC messages include `struct bfi_iocfc_cfg_s`, `struct bfi_iocfc_cfgrsp_s`, queue-register data, interrupt attributes, boot WWNs, config request/reply, interrupt config, and queue update messages.
- FAA definitions include fabric-acquired address enable/query/address message structures.
- FC port messages include enable/disable/service-parameter/stats requests, link event notifications, and trunk state-change notifications.
- FCXP pass-through uses `struct bfi_fcxp_send_req_s` and `struct bfi_fcxp_send_rsp_s`, with request/response DMA address-length pairs and FC headers.
- LPS messages describe login/logout/N2N PID requests and login/logout/CVL responses.
- RPORT and ITN sections define create/delete/speed/nexus messages and service-level error recovery notifications.
- IOIM structures include `struct bfi_ioim_req_s`, `enum bfi_ioim_status`, `struct bfi_ioim_rsp_s`, and abort request messages.
- TSKIM structures include task-management request/abort/response messages and `enum bfi_tskim_status`.
- MSI-X enums define vector ranges for Crossbow and Catapult ASIC families.

## Control Flow
- IOCFC setup sends a config request pointing to a DMA-resident `bfi_iocfc_cfg_s`; firmware fills config response data including queue registers, firmware capabilities, boot WWNs, and PBC config.
- FC port and lport services use H2I requests and I2H events/responses to bring up ports, perform logins, and notify link/trunk changes.
- RPORT creation produces firmware handles used by ITN creation and later IO/FCXP operations.
- SCSI IO requests package FCP command data, IO tag, rport handle, inline SGEs, timeout, and DIF fields; firmware completions return IO status, SCSI status, sense length, residue flags, and reuse information.
- Task-management requests send LUN or target reset semantics and complete through `bfi_tskim_rsp_s` with a task status consumed by `bfad_im.c`.
- FCXP pass-through sends ELS/CT frames with request and response DMA buffers and completes with response length/status.

## Dependencies
- Includes `bfi.h` for common BFI headers, DMA address structures, message classes, and helper macros.
- Includes `bfa_fc.h` for FC header and FCP command types.
- Includes `bfa_defs_svc.h` for service-layer structs such as port config/link state, QoS, loop info, and IOCFC attributes.
- Consumed indirectly by BFA HAL/FCS modules that BFAD calls from `bfad_im.c`, `bfad_bsg.c`, and `bfad_attr.c`.

## Integration Points
- `bfad_im.c` interprets `enum bfi_ioim_status` and `enum bfi_tskim_status` in IO and task-management callbacks.
- `bfad_bsg.c` ELS/CT pass-through ultimately maps to the FCXP request/response contract defined here.
- Core BFAD config and boot-link-delay behavior use IOCFC boot WWN and queue config concepts from this header.
- Interrupt setup uses the MSI-X vector definitions to map firmware completion/event queues to PCI vectors.

## Risks
- Like `bfi.h`, this is firmware ABI surface and uses packed structures, endian-specific fields, and bitfields that must remain firmware-compatible.
- IO completion status semantics drive SCSI result mapping; adding or changing status values requires review in `bfad_im.c`.
- IO request structures assume maximum CDB and SGE limits; host-template queue and SG sizing must stay compatible with firmware capabilities.
- FCXP request/response length fields and DMA address pairs are security-sensitive when exposed through BSG pass-through.
- MSI-X vector constants are ASIC-specific; incorrect use can misroute interrupts or leave queues unserviced.

## Test/Build Signals
- Build coverage should verify all BFA modules agree on struct names and enum values from this header.
- ABI tests should validate packed sizes/offsets for IOCFC, FCXP, IOIM, and TSKIM messages against firmware documentation.
- Runtime signals include IOCFC configuration success, port link events, lport login, rport/itnim creation, SCSI I/O completion mapping, task-management completion, FCXP pass-through, and MSI-X interrupt delivery.
