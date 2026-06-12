# Research: sources/linux/tools/testing/selftests/filelock/ofdlocks.c

## Purpose
Checks open-file-description lock conflict and query semantics, including `F_OFD_GETLK` with `F_UNLCK`.

## Important APIs/Data Structures
`fcntl(F_OFD_SETLK)`, `fcntl(F_OFD_GETLK)`, `struct flock`, `open`, `unlink`, `memcmp`, and kselftest messages.

## Control Flow
The program creates `/tmp/aa`, opens it twice, unlinks it, sets an OFD read lock on the first fd, verifies another fd's read lock does not conflict, verifies a write lock query does conflict, queries lock info using `F_UNLCK`, repeats with `l_len == 0` and expects identical info, then checks the second fd has no lock info of its own.

## Dependencies
Requires kernel OFD locks, writable `/tmp`, and libc exposing `F_OFD_SETLK/F_OFD_GETLK`.

## Integration Points
Targets VFS file lock behavior for open-file-description locks.

## Risks
Uses `assert` for open failures rather than kselftest skip. The message for write-lock non-conflict says `[SUCCESS]` even though it returns failure, so logs must be interpreted with exit status.

## Test/Build Signals
Exit zero is pass; nonzero returns on unexpected fcntl results, with informational messages printed through `ksft_print_msg`.
