# Research: sources/linux/fs/smb/common/smbfsctl.h

## Purpose
This header centralizes SMB/CIFS/SMB2 FSCTL and IOCTL numeric definitions plus reparse-tag constants. It lets SMB request handlers identify Windows filesystem control operations and report or interpret reparse-point metadata consistently.

## Important APIs/Data Structures
The file defines bit masks for FSCTL device, access, function, and method fields, then enumerates many FSCTL codes including DFS referral, oplock, compression, sparse, zero-data, object-id, reparse-point, pipe, snapshot, copy-chunk, resiliency, negotiate validation, and network-interface queries. Reparse constants include DFS, symlink, NFS, WSL, AF_UNIX, and Azure File Sync tags. `IS_REPARSE_TAG_NAME_SURROGATE(tag)` checks the name-surrogate bit.

## Control Flow
There is no direct execution. Runtime control flow in consumers is typically a switch or dispatch table over FSCTL values, with tag checks for reparse handling and the `SMB2_0_IOCTL_IS_FSCTL` flag distinguishing FSCTL requests from non-FSCTL IOCTLs.

## Dependencies
The file is self-contained except for ordinary integer macro semantics. It documents its values against MS-SMB2 and MS-FSCC and assumes consumers treat the constants as 32-bit wire/protocol values.

## Integration Points
SMB2 IOCTL handlers, DFS handling, pipe operations, reparse-point queries, copy offload, snapshot enumeration, and negotiate validation all use these constants. Server and common code can include this header to avoid duplicating protocol numbers.

## Risks
Incorrect numeric constants cause silent protocol incompatibility because clients dispatch behavior by exact FSCTL value. Several entries are marked as needing structure definitions or verification, so unsupported or partially implemented codes must still be rejected safely.

## Test/Build Signals
Build signals are mostly inclusion and switch-case compilation. Runtime signals should include SMB2 IOCTL tests for supported FSCTLs, rejection tests for unimplemented codes, and exact reparse-tag behavior for symlink, DFS, and name-surrogate cases.
