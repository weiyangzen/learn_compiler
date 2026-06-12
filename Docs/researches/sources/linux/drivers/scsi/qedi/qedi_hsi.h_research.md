# Research: sources/linux/drivers/scsi/qedi/qedi_hsi.h

## Purpose

`qedi_hsi.h` is the local qedi hardware-software interface aggregation header. It pulls in common QED HSI definitions and adds qedi-specific command queue element metadata for iSCSI command headers.

## Important APIs/Data Structures

- `struct iscsi_cmdqe` represents an iSCSI command queue element with connection ID, invalid-command flag, command header type, reserved fields, and command payload words.
- `enum iscsi_cmd_hdr_type` classifies command headers as BHS-only, BHS with AHS, or AHS-only.
- `MAX_ISCSI_CMD_HDR_TYPE` provides the enum boundary.

## Control Flow

There is no executable control flow. The header establishes structure layouts consumed by qedi and QED firmware-facing code.

## Dependencies

The header includes QED common HSI, storage common, TCP common, and iSCSI common headers. Those includes provide the larger firmware ABI used by `qedi_fw_api.c`, `qedi_fw_scsi.h`, and `qedi.h`.

## Integration Points

- `qedi.h` includes this header before defining driver-private state.
- `qedi_fw_scsi.h` includes it to access SCSI SGE and register-pair HSI types.
- `qedi_fw_api.c` relies on the imported iSCSI context, WQE, and bitfield definitions.

## Risks

- HSI structs are ABI-sensitive; field size or packing changes must match firmware expectations.
- `__PREVENT_QED_HSI__` is defined in some including headers to control QED header inclusion behavior, so include order matters.
- The command payload is an untyped word array, making caller-side interpretation critical.

## Test/Build Signals

- Compile success validates that the QED HSI include set is available.
- Firmware interaction tests validate that the local `iscsi_cmdqe` layout and imported HSI fields match what hardware expects.
