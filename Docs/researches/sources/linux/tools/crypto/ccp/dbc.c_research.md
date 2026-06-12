# Research: sources/linux/tools/crypto/ccp/dbc.c

## Purpose
`dbc.c` provides C wrapper functions around AMD PSP Dynamic Boost Control ioctls for use from Python ctypes.

## Important APIs/Data Structures
The exported functions are `get_nonce()`, `set_uid()`, and `process_param()`. They wrap `struct dbc_user_nonce`, `struct dbc_user_setuid`, and `struct dbc_user_param` from `linux/psp-dbc.h`, using `DBCIOCNONCE`, `DBCIOCUID`, and `DBCIOCPARAM`.

## Control Flow
Each function validates required pointer arguments with `assert()`, populates the corresponding ioctl structure, calls `ioctl()`, copies output fields back to caller buffers where needed, and returns `errno` on failure or zero on success.

## Dependencies
It depends on the kernel PSP DBC UAPI header, libc `ioctl()`, and callers passing a valid fd for `/dev/dbc`.

## Integration Points
The shared object is loaded by `dbc.py`, which exposes Python-friendly functions. `dbc_cli.py` and `test_dbc.py` then exercise those wrappers.

## Risks
The functions return positive errno values rather than setting Python exceptions directly; wrappers must preserve that contract. `assert()` may be compiled out with `NDEBUG`, reducing pointer validation. Buffer sizes are assumed to match UAPI constants.

## Test/Build Signals
Build via the local Makefile produces `dbc_library.so`. Runtime validation requires `/dev/dbc`; tests in `test_dbc.py` cover invalid ioctls, signatures, and unfused-system behavior.
