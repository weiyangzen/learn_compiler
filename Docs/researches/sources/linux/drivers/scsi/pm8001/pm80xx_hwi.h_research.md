# Research: sources/linux/drivers/scsi/pm8001/pm80xx_hwi.h

## Purpose

`pm80xx_hwi.h` defines the PM80xx/SPCv firmware ABI used by the PM8001 driver. It provides inbound and outbound MPI opcode constants, PHY/link/timer/encryption/status values, packed request and response payload layouts, hardware event and I/O status codes, table offsets, scratchpad/doorbell register offsets, reset constants, and firmware readiness timing. The C implementation uses this header as the authoritative contract for building IOMBs and decoding firmware responses.

## Important APIs and Data Structures

- Inbound opcodes such as `OPC_INB_PHYSTART`, `OPC_INB_SSPINIIOSTART`, `OPC_INB_SMP_REQUEST`, `OPC_INB_SATA_HOST_OPSTART`, `OPC_INB_REG_DEV`, `OPC_INB_SET_CONTROLLER_CONFIG`, `OPC_INB_KEK_MANAGEMENT`, `OPC_INB_SSP_INI_DIF_ENC_IO`, and `OPC_INB_SATA_DIF_ENC_IO` identify commands sent to firmware.
- Outbound opcodes such as `OPC_OUB_SSP_COMP`, `OPC_OUB_SMP_COMP`, `OPC_OUB_SATA_COMP`, `OPC_OUB_HW_EVENT`, `OPC_OUB_DEV_REGIST`, `OPC_OUB_PHY_START_RESP`, `OPC_OUB_SET_CONTROLLER_CONFIG`, and `OPC_OUB_KEK_MANAGEMENT_RESP` identify response/event IOMBs.
- `struct mpi_msg_hdr` describes the common message header bit layout, including opcode, queue id, buffer count, and valid bit.
- Command payloads include `phy_start_req`, `phy_stop_req`, `reg_dev_req`, `dereg_dev_req`, `local_phy_ctl_req`, `port_ctl_req`, `hw_event_ack_req`, `smp_req`, `task_abort_req`, `set_dev_state_req`, `sata_start_req`, `ssp_ini_tm_start_req`, `ssp_ini_io_start_req`, `ssp_dif_enc_io_req`, `fw_flash_Update_req`, NVM data requests, controller config requests, KEK/DEK requests, and PHY profile requests.
- Response/event payloads include `sata_completion_resp`, `hw_event_resp`, `thermal_hw_event`, `dev_reg_resp`, `phy_start_resp`, `phy_stop_resp`, `ssp_completion_resp`, `sata_event_resp`, `ssp_event_resp`, `general_event_resp`, `smp_completion_resp`, NVM responses, controller config responses, KEK/DEK responses, PHY profile responses, flash responses, and `ssp_coalesced_comp_resp`.
- Register and table offset groups cover main config table, general status table, PHY attributes, inbound/outbound queue tables, MSGU doorbells and interrupt masks, scratchpads, MSIX entries, soft reset, BAR shifting, and device registration status.

## Control Flow

The header does not execute control flow, but it shapes every PM80xx control path. Initialization code reads scratchpad and main-table offsets defined here, validates firmware state against scratchpad masks, writes main/inbound/outbound queue table offsets, and checks `GST_MPI_STATE_*`. Request builders fill the packed request structs and choose `OPC_INB_*` values. Outbound queue processing masks the message header opcode and dispatches based on `OPC_OUB_*`. Event handlers compare `HW_EVENT_*` and `PORT_*` values, while completion handlers translate `IO_*` status constants into libsas/libata statuses.

## Dependencies

- Includes `<linux/types.h>` for fixed-size and endian-qualified integer types and `<scsi/libsas.h>` for SAS frame structures and constants.
- Uses `struct sas_identify_frame` and local `sas_identify_frame_local` layouts for firmware identify payloads.
- Depends on compiler packing/alignment attributes and endian bitfield configuration (`__LITTLE_ENDIAN_BITFIELD` or `__BIG_ENDIAN_BITFIELD`) to match hardware wire format.
- Constants are consumed by `pm80xx_hwi.c` and by any other PM8001 driver code that constructs or decodes PM80xx IOMBs.

## Integration Points

- The ABI structs are passed directly to `pm8001_mpi_build_cmd()` by hardware-interface code and are copied from outbound queue memory in response handlers.
- Queue and table offset macros integrate with host memory allocation and firmware configuration tables through `pm8001_hba_info` table address fields.
- Error/status values integrate with libsas completion mapping in `pm80xx_hwi.c`.
- Scratchpad and MSGU macros integrate with PCI BAR register access helpers to drive firmware readiness, interrupts, resets, and fatal error detection.
- Encryption constants and request fields integrate with PM80xx encrypted SSP/SATA command construction and KEK/DEK management responses.

## Risks

- This file is a hardware ABI boundary; changing struct order, packing, alignment, endianness annotations, or opcode values can break firmware communication.
- Bitfield definitions depend on kernel endian configuration. Unsupported bitfield order triggers a build-time error.
- The status macro `IO_XFR_ERROR_DEK_INDEX_OUT_OF_BOUNDS0x2046` appears malformed because the name and value are not separated; code that tries to use the intended symbol would fail to compile.
- Duplicate base-address macros appear for `MBIC_AAP1_ADDR_BASE`, `MBIC_IOP_ADDR_BASE`, and `GSM_ADDR_BASE`; identical definitions reduce immediate risk but make future edits easier to desynchronize.
- Several comments contain stale size wording or spelling issues; the actual packed layouts are more important than comments, but comment drift can mislead future ABI work.

## Test/Build Signals

- Build should validate that all packed structs and macros compile under the target kernel endian configuration.
- Request/response structure changes require runtime validation with firmware: successful MPI initialization, PHY start/stop, device registration, SSP/SMP/SATA I/O, and firmware event handling.
- Register/table offset changes require hardware smoke tests around firmware readiness, queue setup, interrupt delivery, reset, and fatal/non-fatal dump paths.
- Status-code additions should be checked against all switch statements in `pm80xx_hwi.c` so new firmware statuses are not reported as unknown or mapped incorrectly.
