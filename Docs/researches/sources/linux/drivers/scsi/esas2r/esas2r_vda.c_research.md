# Research: sources/linux/drivers/scsi/esas2r/esas2r_vda.c

## Purpose

`esas2r_vda.c` formats ESAS2R firmware requests for the ATTO VDA interface. It validates VDA ioctl versions/functions, builds VDA flash, CLI, management, configuration, general-service-version, asynchronous-event, and generic ioctl requests, prepares S/G lists, converts VDA payload endian fields, and translates firmware completion data back into caller buffers.

## Important APIs and Data Structures

The main public API is `esas2r_process_vda_ioctl`, used for user-visible VDA ioctl execution. Builder APIs are `esas2r_build_flash_req`, `esas2r_build_mgt_req`, `esas2r_build_ae_req`, `esas2r_build_ioctl_req`, and `esas2r_build_cfg_req`.

Private helpers are `esas2r_complete_vda_ioctl` and `clear_vda_request`. The static `esas2r_vdaioctl_versions` table maps VDA function numbers to supported ioctl versions.

Important structures include `struct atto_ioctl_vda`, `union atto_vda_req`, `struct atto_vda_flash_req`, `struct atto_vda_mgmt_req`, `struct atto_vda_cfg_req`, `struct atto_vda_ioctl_req`, `struct atto_vda_ae_req`, `struct esas2r_request`, and `struct esas2r_sg_context`.

## Control Flow

`esas2r_process_vda_ioctl` initializes status fields, rejects unknown functions, unsupported versions, and degraded-mode adapters, clears the request for non-SCSI functions, installs `esas2r_complete_vda_ioctl` as the interrupt callback, then switches on the requested VDA function.

Flash requests validate subfunctions and set file S/G placement for read/write operations. CLI requests set command response and data lengths. Management requests handle two S/G cases: some commands build a payload S/G list first, while normal management data is S/G-mapped from the command area after endian conversion. Configuration requests only support `VDA_CFG_GET_INIT` here. GSV requests are completed locally by returning the version table and `RS_SUCCESS`.

When `datalen` is nonzero, the function initializes an S/G context on the selected first SGE, builds the S/G list, and fails with `ATTO_STS_OUT_OF_RSRC` if S/G construction fails. Successful non-local requests are started with `esas2r_start_request`.

Completion updates `vi->vda_status`, copies flash file size, management scan generation/device index/length, configuration initialization version fields, or CLI response length depending on function. Builder helpers used by other driver paths clear and fill firmware request unions directly.

## Dependencies

This file includes `esas2r.h` and depends on VDA function/subfunction constants, ATTO status constants, ESAS2R request metadata, adapter flags including `AF_DEGRADED_MODE` and `AF_LEGACY_SGE_MODE`, endian helpers, `offsetof`, S/G construction helpers, and `esas2r_start_request`.

It calls endian conversion helpers `esas2r_nuxi_mgt_data` and `esas2r_nuxi_cfg_data`, implemented in `esas2r_main.c`.

## Integration Points

`esas2r_ioctl.c` calls `esas2r_process_vda_ioctl` from the VDA sysfs/read path and builds generic VDA ioctl requests for CSMI, SMP, and HBA tunnel commands through `esas2r_build_ioctl_req`.

Firmware initialization, asynchronous event registration, flash, and management helpers elsewhere in the driver use the builder APIs to produce correctly formatted VDA requests without going through the user ioctl wrapper.

## Risks

The management ioctl path has several length and offset variants. Incorrect `data_length`, `cmd.mgt.data_length`, or `sgc->cur_offset` values can map the wrong region or produce invalid firmware payloads.

`VDA_FUNC_GSV` sets success locally but still falls through to `esas2r_start_request` in the shared tail because no early return occurs after the switch. Correctness depends on `datalen` and the prepared request state being acceptable for the broader request path.

Endian conversion helpers mutate caller-provided data in place before copying or submitting it. Callers must know whether the buffer is in host or firmware byte order at each boundary.

Builder helpers preserve only the SCSI handle across `clear_vda_request`; any caller-provided fields not rebuilt afterward will be lost.

## Test and Build Signals

Build signals include valid VDA structure offsets for `offsetof`-based S/G offsets, no missing function/version constants, and correct request union field names.

Runtime validation should cover every accepted VDA function, unsupported function/version rejection, degraded-mode rejection, flash info/read/write, CLI command response length handling, management commands with payload and command-data S/G lists, configuration get-init response formatting, generic ioctl request building, asynchronous-event request building in legacy and PRDE S/G modes, and completion status propagation.
