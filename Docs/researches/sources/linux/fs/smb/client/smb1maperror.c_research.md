# Research: sources/linux/fs/smb/client/smb1maperror.c

## Purpose
This file maps SMB1 server errors to Linux `errno` values. It supports both legacy DOS/SRV error classes and NTSTATUS responses, then provides initialization-time sortedness checks and KUnit-only exported search hooks.

## Important APIs/Data Structures
- `map_smb_to_linux_error()` is the primary mapper from an SMB response buffer to POSIX error code.
- `map_and_check_smb_error()` wraps mapping and triggers reconnect on legacy `ERRbaduid`.
- `smb1_init_maperror()` verifies generated mapping tables are sorted for binary search.
- Generated tables are included from `smb1_err_dos_map.c`, `smb1_err_srv_map.c`, and `smb1_mapping_table.c`.
- Table element types are `struct smb_to_posix_error` and `struct ntstatus_to_dos_err`.

## Control Flow
Mapping begins with the SMB header status. If the status is zero, it returns success. If `SMBFLG2_ERR_STATUS` is set, the NTSTATUS value is binary-searched in `ntstatus_to_dos_map`, optionally logged, translated into a DOS class/code pair, and then mapped to POSIX. If legacy error fields are present, the file searches the DOS or SRV table directly. Special NTSTATUS values that do not translate cleanly override the result for not-a-reparse-point and privilege-not-held cases.

## Dependencies
The file depends on SMB1 header definitions, legacy SMB error constants, NTSTATUS constants, CIFS debug/trace helpers, and the kernel `bsearch` helper. KUnit support is gated by `CONFIG_SMB1_KUNIT_TESTS`.

## Integration Points
`smb1ops.c` assigns `.map_error = map_smb_to_linux_error`, and SMB1 transport receive code can use `map_and_check_smb_error()` for reconnect-sensitive checks. The KUnit test file consumes exported wrappers and table pointers when configured.

## Risks
Binary search correctness depends entirely on sorted generated tables; stale or unsorted generated includes would cause false unmapped errors. Unknown errors fall back to `-EIO`, which is safe but loses specificity. Reconnect signaling for `ERRbaduid` only applies to legacy DOS error responses, not NTSTATUS responses.

## Test/Build Signals
`smb1_init_maperror()` provides boot/module init validation of table ordering. `smb1maperror_test.c` provides KUnit coverage that every table entry can be found by the relevant binary-search wrapper. Runtime signals include expected POSIX error values, reconnect on `ERRbaduid`, and `smb_EIO2()` trace emission for unmapped `-EIO` responses.
