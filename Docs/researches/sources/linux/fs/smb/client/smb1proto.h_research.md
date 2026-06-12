# Research: sources/linux/fs/smb/client/smb1proto.h

## Purpose
This header declares the internal SMB1/CIFS client interface. It collects command prototypes, transport hooks, signing/error/debug helpers, operation-table exports, session setup, and small inline helpers for SMB1 buffer layout.

## Important APIs/Data Structures
- `struct cifs_unix_set_info_args` packages Unix extension metadata for SMB1 set-info calls.
- Command prototypes cover negotiate, tree connect/disconnect, echo/logoff, create/open/close, read/write, locking, rename/link/symlink, reparse queries, ACLs, xattrs, path/file info, directory search, DFS, filesystem info, and set-info operations.
- Helper prototypes include `cifs_sign_rqst()`, `cifs_verify_signature()`, `map_smb_to_linux_error()`, `header_assemble()`, `is_valid_oplock_break()`, and `smbCalcSize()`.
- Exports include `smb1_operations`, `smb1_values`, and `reset_cifs_unix_caps()`.
- Inline helpers include `get_mid()`, `compare_mid()`, `BCC()`, `pByteArea()`, `get_bcc()`, and `put_bcc()`.

## Control Flow
The header itself only declares interfaces and simple pointer arithmetic helpers. Its preprocessor guard `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` gates the SMB1 API surface so insecure legacy SMB1 support can be compiled out.

## Dependencies
It includes Linux uid/gid types, unaligned access helpers, common SMB2 PDU definitions reused by CIFS structures, and CIFS global structures. It relies on `smb1pdu.h` types being visible through surrounding includes in implementation files.

## Integration Points
This is the contract between SMB1 command implementation files, SMB1 operation binding in `smb1ops.c`, SMB1 transport code, tests, and shared CIFS code. The KUnit-only declarations expose maperror internals to `smb1maperror_test.c` when `CONFIG_SMB1_KUNIT_TESTS` is enabled.

## Risks
Because this header is broad, prototype drift can break many SMB1 files at once. The inline byte-count helpers assume a valid SMB header and word count; misuse on short or malformed buffers can produce invalid pointers. The legacy feature gate must remain consistent with call sites to avoid unresolved symbols when SMB1 is disabled.

## Test/Build Signals
The best signal is compiling with SMB1 enabled and disabled, plus compiling with `CONFIG_SMB1_KUNIT_TESTS`. Runtime signals are indirect: all SMB1 operation paths depend on these prototypes and helpers to build and parse valid packets.
