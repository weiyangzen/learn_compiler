# Research: sources/linux/fs/smb/server/smbfsctl.h

## Purpose
Defines SMB/CIFS/SMB2 FSCTL and IOCTL control codes plus selected reparse tags used by server-side ioctl handling.

## Important APIs/Data Structures
The file is macro-only. It defines FSCTL values for DFS referrals, oplock requests, volume operations, object IDs, reparse points, sparse/zero data, copy chunk, resume keys, validate negotiate info, network interface query, and pipe controls. It also defines NTFS/HSM/SIS and WSL reparse tag constants.

## Control Flow
No executable control flow exists here. SMB ioctl dispatch code uses these numeric constants to compare incoming control codes and select the correct handler.

## Dependencies
Only relies on standard integer macro usage and `cpu_to_le32` for little-endian WSL reparse tags.

## Integration Points
Included by SMB ioctl/FSCTL command implementations that answer or reject client requests such as `FSCTL_VALIDATE_NEGOTIATE_INFO`, `FSCTL_COPYCHUNK`, and reparse-point operations.

## Risks
These values are protocol ABI. A wrong constant can route a client request to the wrong handler or make clients believe a feature is unsupported. Many entries are noted as future-use or lacking structure definitions, so support must be added carefully.

## Test/Build Signals
Compile signal is straightforward include correctness. Runtime coverage should exercise SMB2 IOCTL requests, especially validate-negotiate, copy-chunk, sparse/zero data, network-interface info, and unsupported FSCTL error responses.
