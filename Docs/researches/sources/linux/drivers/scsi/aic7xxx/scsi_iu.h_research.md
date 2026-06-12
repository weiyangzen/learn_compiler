# Research: sources/linux/drivers/scsi/aic7xxx/scsi_iu.h

## Purpose
This public-domain header defines SCSI information unit status response layout and constants needed for packetized SCSI response handling. It provides helpers to locate response and sense payloads inside a status IU and constants for task-management functions.

## Important APIs/data structures
`struct scsi_status_iu_header` contains reserved bytes, flags, SCSI status, four-byte sense length, four-byte packet-failure length, and a flexible first byte of packet-failure data. `SIU_SNSVALID` and `SIU_RSPVALID` describe which optional payloads are present. `SIU_PKTFAIL_CODE()` extracts the packet failure code using `scsi_4btoul()`, while `SIU_SENSE_OFFSET()` computes where sense data starts after any valid response payload. Constants define packet failure codes and task management function codes such as abort task, clear task set, LUN reset, target reset, and clear ACA.

## Control flow
There is no function body control flow. The offset macros branch at expression level on `SIU_RSPVALID` to include or skip packet-failure bytes when calculating the sense data offset.

## Dependencies
The header assumes `u_int8_t` is defined and that `scsi_4btoul()` is available from `aiclib.h` or an equivalent include before macro use. It also assumes callers pass a valid pointer to an IU buffer large enough for the fields and optional payload lengths.

## Integration points
The aic7xxx packetized SCSI paths can parse status IUs with these constants when checking response validity, packet failure reasons, and sense data placement. Task-management constants align with SCSI protocol values used when constructing or interpreting management requests.

## Risks
The macros trust length fields from hardware/device data; callers must validate total buffer size before dereferencing computed offsets. `pkt_failures[1]` is a trailing placeholder, not a full array, so direct structure-size assumptions can be wrong for variable-length payloads. Endianness conversion depends on `scsi_4btoul()` and four readable bytes.

## Test/build signals
Build signals include successful compilation of consumers with the required type and helper definitions visible. Tests should parse representative IUs with no optional data, response-only data, sense-only data, and both response and sense data, validating computed offsets and packet failure code extraction.
