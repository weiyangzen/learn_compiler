# Research: sources/linux/fs/smb/client/smb2glob.h

## Purpose
This header defines small SMB2-wide constants and data structures shared by SMB2 client implementation files. Its most important role in this subset is naming compound-operation identifiers used by the path/inode compound engine and defining the NTSTATUS-to-POSIX error mapping record shape.

## Important APIs and Data Structures
`enum smb2_compound_ops` assigns identifiers for open-operation-close style compound commands, including set info, query info, mkdir, rename, hardlink, set EOF, unlink, POSIX query info, set/get reparse point, query WSL EAs, and open-query fallback.

The chain flag macros `CHAINED_REQUEST`, `START_OF_CHAIN`, `END_OF_CHAIN`, and `RELATED_REQUEST` describe request chaining state for compound or chained read construction.

`struct status_to_posix_error` contains an SMB2/NT status code, the mapped Linux negative errno, and a printable status string. `smb2maperror.c` stores generated entries of this type and exposes test-only views of that table.

## Control Flow
The header has no executable control flow. It provides compile-time constants consumed by source files. In this subset, `smb2inode.c` switches on `enum smb2_compound_ops` values inside `smb2_compound_op()`, while `smb2maperror.c` performs binary searches over arrays of `struct status_to_posix_error`.

## Dependencies
The header assumes kernel integer aliases such as `__u32` are available through files that include it after CIFS or kernel headers. It is protected by `_SMB2_GLOB_H` include guards and carries no direct includes itself.

## Integration Points
`smb2inode.c` depends on the enum values as the command contract between path operation wrappers and the compound-operation engine. `smb2maperror.c` and `smb2maperror_test.c` depend on `struct status_to_posix_error` for production mapping and KUnit validation.

The chain flag macros are available to other SMB2 request construction code that needs to represent start, continuation, end, or related request state.

## Risks
Adding, removing, or reordering `enum smb2_compound_ops` values requires corresponding updates wherever arrays or switch statements are keyed by those commands. The values currently start at 1, so code must not assume zero is a valid operation.

`struct status_to_posix_error` uses `char *status_string` rather than `const char *`, even though table entries are static strings. Writers should avoid mutating those strings.

## Test and Build Signals
Build signals include successful compilation of SMB2 inode, maperror, and test files that include this header. Functional signals come indirectly from compound path operations selecting the correct switch arm and from KUnit maperror tests comparing table entries through this struct.
