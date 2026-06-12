# Research: sources/linux/include/scsi/srp.h

## Purpose
Defines the wire-format constants and information-unit structures for the SCSI RDMA Protocol (SRP), based on draft revision 16a with selected SRP2 additions. The header is an ABI contract between SRP initiator/target code and transport layers that serialize login, command, response, logout, credit, and asynchronous event messages.

## Important APIs/Data Structures
The file is primarily data definitions: SRP opcode enums, descriptor format constants, task-management function constants, login rejection reasons, and InfiniBand I/O class values. Important structures include `srp_direct_buf`, `srp_indirect_buf`, and `srp_imm_buf` for data descriptors; `srp_login_req`, `srp_login_req_rdma`, `srp_login_rsp`, and `srp_login_rej` for session setup; `srp_cmd`, `srp_rsp`, and `srp_tsk_mgmt` for SCSI command execution; and credit/AER structures for flow control and events. Several structures are explicitly packed or aligned because the protocol mandates non-natural offsets.

## Control Flow
SRP users build a login request, negotiate buffer descriptor formats and immediate-data support, then send command or task-management IUs with direct, indirect, or immediate data descriptors. Responses carry request-limit deltas, SCSI status, residual counts, and optional sense or response payloads. Logout, credit request/response, and asynchronous event request/response structures support session teardown, flow control, and target-originated event reporting.

## Dependencies
Includes `<linux/types.h>` for fixed-width and endian-qualified integer types and `<scsi/scsi.h>` for `struct scsi_lun`. It relies on Linux endian annotations such as `__be16`, `__be32`, and `__be64` to describe wire-endian fields.

## Integration Points
Consumed by SRP initiator and target transports, including virtualized SRP users such as `viosrp.h`, to serialize and parse protocol information units. The RDMA login variant is specifically shaped for RDMA/CM private-data limits and maps to the same semantic fields as the full login request.

## Risks
The main risks are ABI drift, host-endian misuse, and structure padding changes. The descriptor and response structures intentionally use packing/alignment to match protocol sizes, so adding fields or removing attributes would break interoperability. Flexible arrays require callers to validate IU lengths before accessing trailing descriptor or data payloads.

## Test/Build Signals
Build signals come from SCSI SRP transport users compiling against the structs and constants. Runtime signals include successful login negotiation, correct descriptor parsing for direct/indirect/immediate buffers, valid residual and sense handling, and clean behavior across 32-bit and 64-bit architectures where padding would otherwise differ.
