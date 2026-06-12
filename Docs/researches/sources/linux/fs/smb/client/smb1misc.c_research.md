# Research: sources/linux/fs/smb/client/smb1misc.c

## Purpose
This file contains SMB1 miscellaneous helpers for assembling SMB headers, detecting oplock breaks and directory-change notifications, and calculating SMB message sizes.

## Important APIs/Data Structures
- `header_assemble()` initializes a `struct smb_hdr` for a command, tree connection, and word count.
- `is_valid_oplock_break()` identifies server-initiated oplock break requests, lock break responses, and change-notify responses.
- `smbCalcSize()` computes SMB message length from header size, word count, byte-count field, and byte area.
- It uses `struct smb_com_lock_req`, `struct smb_com_transaction_change_notify_rsp`, `struct file_notify_information`, and CIFS session/tree/file lists.

## Control Flow
Header assembly zeroes the SMB header area, fills protocol magic, command, flags, PID, TID, UID, MID, signing, DFS, Unicode/status capabilities, and word count, then returns the fixed request length including the byte-count field. Oplock detection first handles NT transact change-notify responses, then checks for `SMB_COM_LOCKING_ANDX` requests with `LOCKING_ANDX_OPLOCK_RELEASE`, finds the matching tree and open file by TID and FID, marks the inode for oplock break, updates cached oplock state, and queues break handling.

## Dependencies
The file depends on SMB1 protocol definitions, CIFS global session/tree/file structures, SMB error constants, NTSTATUS constants, and debug helpers. It uses `cifs_tcp_ses_lock`, per-tree open-file locks, and helper functions such as `get_bcc()`, `get_next_mid()`, and `cifs_queue_oplock_break()`.

## Integration Points
`smb1proto.h` exports these helpers, and `smb1ops.c` wires `is_valid_oplock_break()` and `smbCalcSize()` into `smb1_operations`. SMB1 request construction paths use `header_assemble()` through lower-level command builders.

## Risks
Oplock handling traverses global session and open-file lists under locks; mismatched lock ordering or stale entries can cause races. Change-notify parsing must validate offsets against the received buffer length to avoid out-of-bounds access. Header assembly embeds signing and capability policy, so changes can affect every SMB1 command.

## Test/Build Signals
Runtime signals include correct MID assignment, signed-flag propagation, valid oplock-break queuing, and robust handling of invalid notify offsets. Packet-size tests should compare `smbCalcSize()` against known SMB1 PDUs. Oplock behavior is best validated with concurrent open/cache scenarios against an SMB1-capable server.
