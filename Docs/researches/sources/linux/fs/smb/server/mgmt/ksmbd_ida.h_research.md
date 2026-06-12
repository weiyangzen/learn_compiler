# Research: sources/linux/fs/smb/server/mgmt/ksmbd_ida.h

## Purpose
`ksmbd_ida.h` declares KSMBD ID allocation helpers and documents SMB2 reserved identifier rules for TIDs and UIDs.

## Important APIs/Data Structures
The header exposes acquisition helpers for SMB2 TIDs, SMB2 UIDs, async message IDs, generic IDs, and `ksmbd_release_id()`. It includes comments from SMB2 identifier generation rules: TID `0xFFFF` is reserved, and UID `0xFFFE` should not be used.

## Control Flow
The header has no runtime logic. Consumers call the appropriate helper based on the protocol namespace they are allocating from, then release the ID during teardown.

## Dependencies
It depends on Linux slab and IDR/IDA definitions. Implementations are in `ksmbd_ida.c`.

## Integration Points
User session code, tree connect code, and work async cleanup include this header to avoid duplicating IDA allocation policy.

## Risks
Using the generic helper where SMB2-specific helper is required can allocate reserved protocol values. The API does not encode ownership of the IDA, so misuse across namespaces is possible.

## Test/Build Signals
Compilation of management code validates declarations. Runtime signals are successful session/tree/async allocation and release across repeated connect/disconnect cycles.
