# Research: sources/linux/fs/smb/client/smb1debug.c

## Purpose
This file provides an SMB1 debug dump helper. It prints selected SMB header fields and, under deep CIFS debug configuration, validates and reports packet sizing details.

## Important APIs/Data Structures
- `cifs_dump_detail(void *buf, size_t buf_len, struct TCP_Server_Info *server)` is the only function.
- It interprets `buf` as `struct smb_hdr`.
- It calls `server->ops->check_message()` and `server->ops->calc_smb_size()` when `CONFIG_CIFS_DEBUG2` is enabled.

## Control Flow
When `CONFIG_CIFS_DEBUG2` is disabled, the function compiles to no runtime work. When enabled, it logs command, error/status, flags, MID, PID, and word count. It then runs the version operation message checker; if the checker does not report an error, it logs the SMB buffer pointer and calculated SMB size.

## Dependencies
The implementation depends on `cifsproto.h`, `smb1proto.h`, and `cifs_debug.h`. Its useful behavior also depends on the active server operation table, which for SMB1 is populated by `smb1ops.c`.

## Integration Points
`cifs_dump_detail()` is exposed through `smb1proto.h` and assigned to `.dump_detail` in `smb1_operations`. Transport and receive paths can call the version operation without knowing the SMB1-specific header format.

## Risks
The helper assumes `buf` points to at least an SMB header when debug output is enabled. It should remain diagnostic-only; adding side effects here would make debug configuration alter behavior. Because it calls operation callbacks, invalid server ops would make debug logging unsafe.

## Test/Build Signals
Normal build coverage checks that the function remains available even without `CONFIG_CIFS_DEBUG2`. Debug builds should show packet detail lines for SMB1 traffic and should not alter packet validation outcomes.
