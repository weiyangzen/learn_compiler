# Research: sources/linux/drivers/scsi/bnx2i/57xx_iscsi_hsi.h

## Purpose
Defines the little-endian/big-endian C structure layout for the bnx2i iSCSI hardware-software interface. It is the firmware ABI for SQ work queue elements, CQ completion queue entries, kernel work queue elements, kernel completion queue entries, page table entries, and request/response unions used by the driver and CNIC firmware.

## Important APIs/Data Structures
Key structures include `struct iscsi_bd`, `struct bnx2i_cmd_request`, `struct bnx2i_cmd_response`, `struct bnx2i_cleanup_request/response`, `struct bnx2i_fw_mp_request/response`, `struct iscsi_kcqe`, `struct iscsi_kwqe_header`, `struct iscsi_kwqe_init1/init2`, `struct iscsi_kwqe_conn_offload1/2/3`, `struct iscsi_kwqe_conn_update`, `struct iscsi_kwqe_conn_destroy`, `struct bnx2i_login_request/response`, `struct bnx2i_logout_request/response`, `struct bnx2i_nop_in_msg`, `struct bnx2i_nop_out_request`, `struct bnx2i_reject_msg`, `struct bnx2i_tmf_request/response`, and `struct bnx2i_text_request/response`. `union iscsi_kwqe`, `union iscsi_request`, and `union iscsi_response` collect the firmware message variants. Field masks define packed bits for task type, ITT index, read/write/final flags, digest and connection update flags, response flags, and response buffer sizing.

## Control Flow
There is no executable logic, but the layout controls driver flow. Send helpers in `bnx2i_hwi.c` cast SQ producer memory to request structures, fill fields from libiscsi headers, and ring doorbells. Completion handlers cast CQ memory or KCQE entries to response structures, reconstruct libiscsi headers, and call `__iscsi_complete_pdu` or wake endpoint wait queues. Init/offload/update/destroy KWQE structures are submitted through CNIC to create and manage firmware connection contexts.

## Dependencies
This header depends on fixed-width kernel integer types and compile-time `__BIG_ENDIAN`/`__LITTLE_ENDIAN` conditionals. It is included by `bnx2i.h` alongside `57xx_iscsi_constants.h`, and its field names are directly referenced by `bnx2i_hwi.c` and other bnx2i source files.

## Integration Points
The file is the shared contract between the Linux driver and NetXtreme II iSCSI firmware. It integrates with `struct qp_info` SQ/RQ/CQ memory in `bnx2i.h`, CNIC `kwqe`/`kcqe` submission and indication callbacks, libiscsi task/header structures, and the module build through the bnx2i object. It also defines the page-table structures used when offloading connections on 570x and 57710 chips.

## Risks
Packing, endian branches, and bit masks are high risk: a field-order mistake can make firmware interpret a request incorrectly or make the driver complete the wrong task. ITT index/type masks must match libiscsi task IDs and the command-response paths. The request and response structures are used by raw casts from DMA memory, so size and alignment must remain compatible with the firmware queue element sizes declared in `bnx2i.h`.

## Test/Build Signals
Compile coverage requires all bnx2i users of these structure fields to build on the target endian. Runtime signals include successful firmware init, connection offload using generated page-table pointers, correct login/text/logout/TMF/NOP response reconstruction, SCSI command completion matching the intended ITT, cleanup completion wakeups, and error KCQE dispatch with correct opcode/status decoding.
