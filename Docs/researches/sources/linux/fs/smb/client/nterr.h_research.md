# Research: sources/linux/fs/smb/client/nterr.h

## Purpose
This header defines NTSTATUS constants and the mapping structure used to translate NT status values to DOS/SMB1-style error classes and codes. It is a protocol constants catalog used by CIFS error handling and generated mapping tables.

## Important APIs and Data Structures
- `struct ntstatus_to_dos_err` stores `dos_class`, `dos_code`, `ntstatus`, and a textual NT error string.
- `NT_ERROR_INVALID_PARAMETER`, `NT_ERROR_INSUFFICIENT_BUFFER`, and `NT_ERROR_INVALID_DATATYPE` define Win32-style error values.
- Hundreds of `NT_STATUS_*` macros define success, warning, and failure status codes.
- Comments beside each NTSTATUS macro document the intended DOS class/code mapping used to generate `smb1_mapping_table.c`.

## Control Flow
The header contains no executable control flow. Its constants are consumed by error mapping and protocol response handling code. The comments are part of the build-time/source-generation contract for SMB1 mapping data.

## Dependencies
The struct uses fixed-width kernel integer typedefs such as `__u8`, `__u16`, and `__u32`. Consumers depend on the constants matching protocol-assigned NTSTATUS numeric values.

## Integration Points
`netmisc.c` includes this header, and other CIFS/SMB error-handling paths use the constants to interpret server replies. The mapping comments integrate with the generated SMB1 mapping table workflow.

## Risks
- Incorrect numeric constants would cause wrong Linux errno translation or protocol behavior.
- Editing comments can affect generation of `smb1_mapping_table.c` because the comments encode DOS class/code mapping metadata.
- New NTSTATUS values must preserve naming, numeric encoding, and mapping comments consistently.

## Test and Build Signals
- Build signals include successful compilation of consumers and generated SMB1 mapping table consistency.
- Test signals should include server errors for common statuses such as access denied, object not found, sharing violation, no more files, delete pending, stopped on symlink, and DFS path not covered, verifying expected Linux errno behavior.
