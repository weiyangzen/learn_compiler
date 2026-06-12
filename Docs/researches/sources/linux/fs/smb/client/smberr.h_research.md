# Research: sources/linux/fs/smb/client/smberr.h

## Purpose
`smberr.h` defines legacy SMB error-class and error-code constants and the small mapping record used to translate SMB errors to POSIX/Linux errors. It preserves names from DOS, server, hardware, and command error classes for older SMB/CIFS compatibility code.

## Important APIs/Data Structures
- `struct smb_to_posix_error` stores an SMB error class, SMB error code, and matching POSIX error.
- Error classes include `SUCCESS`, `ERRDOS`, `ERRSRV`, `ERRHRD`, and `ERRCMD`.
- DOS-class constants cover common conditions such as bad function/path/file, no access, bad fid, no memory, invalid data, sharing/lock issues, file exists, disk full, invalid name, directory not empty, pipe errors, quota, symlink, and too many links.
- Server-class constants cover general server errors, password/account/auth failures, tree id/share/device errors, queue/resource/timeouts, bad UID/PID, unsupported command, and account-expiration cases.
- Comments beside many constants document intended Linux errno mappings such as `-EINVAL`, `-ENOENT`, `-EACCES`, `-ENOSPC`, `-EEXIST`, `-ENOTEMPTY`, and `-EKEYEXPIRED`.

## Control Flow
This header has no runtime control flow. It supplies symbolic constants consumed by error-mapping tables and protocol handling code.

## Dependencies
- It only requires basic C integer compatibility from the including context.
- The constants are part of the CIFS/SMB client compatibility layer and complement SMB2 NTSTATUS mappings found in other files.

## Integration Points
- Legacy SMB error mapping code can instantiate `struct smb_to_posix_error` arrays using these constants.
- Higher-level client code can use the names for readable comparisons or logging when handling non-NTSTATUS errors.
- SMB2-specific files include status mapping from `../common/smb2status.h`; this header remains important for older SMB/CIFS paths in the same client.

## Risks
- Numeric constants are protocol ABI; changing them would break error translation.
- The comments are advisory mappings, not executable behavior. Mapping tables must be kept consistent with these definitions.
- Some constants intentionally overlap or use unusual values from historical SMB behavior, so deduplication or renaming can be unsafe.

## Test/Build Signals
- Build signals are mostly compile-time: users of the legacy constants should resolve without duplicate or missing definitions.
- Error translation tests should verify representative DOS/server errors map to the expected Linux errno values.
- Interop testing with older SMB servers should exercise classic error classes rather than only SMB2 NTSTATUS paths.
