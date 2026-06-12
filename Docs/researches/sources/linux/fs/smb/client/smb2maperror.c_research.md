# Research: sources/linux/fs/smb/client/smb2maperror.c

## Purpose
This file maps SMB2/SMB3 NTSTATUS response codes to Linux POSIX errno values. It provides a generated status table, a binary-search lookup helper, runtime response mapping with tracing/logging, an init-time sortedness check, and KUnit-only exported accessors for table validation.

## Important APIs and Data Structures
`smb2_error_map_table[]` is a static array of `struct status_to_posix_error` populated by including `smb2_mapping_table.c`. The table is expected to be sorted by CPU-endian NT status code in ascending order.

`cmp_smb2_status()` compares a search key with a table entry. `smb2_get_err_map()` uses `__inline_bsearch()` to find the table entry for a status code.

`map_smb2_to_linux_error()` is the production mapper. It reads `struct smb2_hdr::Status`, returns zero for success, optionally logs the mapped status string, emits success or error tracepoints, and defaults unmapped statuses to `-EIO`.

`smb2_init_maperror()` verifies table sortedness at module init. Under `CONFIG_SMB_KUNIT_TESTS`, `smb2_get_err_map_test`, `smb2_error_map_table_test`, and `smb2_error_map_num` are exported specifically to the KUnit module.

## Control Flow
For a successful SMB2 response, `map_smb2_to_linux_error()` traces command completion and returns 0. For nonzero status, it suppresses normal logging for `STATUS_MORE_PROCESSING_REQUIRED` and `STATUS_END_OF_FILE` unless CIFS return-code debugging is active, searches the table, adopts the mapped POSIX error when found, logs diagnostic output when requested, traces the command error, and emits an SMB EIO trace helper if the result remains `-EIO`.

Initialization walks the mapping table linearly from index 1 and returns `-EINVAL` if any entry is lower than its predecessor. The KUnit-only wrappers simply expose the otherwise private table and lookup helper.

## Dependencies
The file depends on Linux errno constants, CIFS debug and EIO tracing helpers, SMB2 protocol declarations, `struct status_to_posix_error` from `smb2glob.h`, NTSTATUS constants from `../common/smb2status.h`, tracepoints, and the generated `smb2_mapping_table.c` include.

## Integration Points
SMB2 receive and compound paths call the server operation `map_error`, which resolves to this mapping behavior for SMB2-family connections. `smb2inode.c` uses mapped errors to decide fallback behavior for access denied, unsupported reparse queries, invalid lease keys, remote DFS links, and replay handling.

The KUnit test file `smb2maperror_test.c` links against the test-only exports when `CONFIG_SMB_KUNIT_TESTS` is enabled.

## Risks
Binary search requires `smb2_error_map_table[]` to remain sorted. The init check detects bad ordering, and the KUnit test checks searchability, but table generation or manual edits remain the key risk.

Unmapped statuses collapse to `-EIO`, which is conservative but can hide protocol distinctions from callers. Logging is conditional and suppresses common nonterminal statuses; debugging unexpected mappings may require CIFS FYI or return-code debug flags.

The generated include is part of the compilation unit, so build failures or semantic changes in `smb2_mapping_table.c` directly affect this mapper even though the file is not locally visible in this subset.

## Test and Build Signals
Build signals include successful compilation with the generated mapping table and tracepoint definitions. Init-time success of `smb2_init_maperror()` confirms ascending table order.

KUnit coverage from `smb2maperror_test.c` validates that every table entry can be found by `smb2_get_err_map()`. Additional behavioral checks should cover success status, mapped known statuses, unmapped status fallback to `-EIO`, and logging suppression for `STATUS_MORE_PROCESSING_REQUIRED` and `STATUS_END_OF_FILE`.
