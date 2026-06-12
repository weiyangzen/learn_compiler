# Research: sources/linux/tools/crypto/ccp/dbc.py

## Purpose
`dbc.py` is the Python ctypes binding for the Dynamic Boost Control shared library. It exposes nonce, UID, and parameter operations to the CLI and tests.

## Important APIs/Data Structures
It defines DBC buffer sizes, parameter message constants, `DEVICE_NODE`, and loads `./dbc_library.so`. Public functions are `get_nonce()`, `set_uid()`, and `process_param()`, with `handle_error()` converting errno codes to `OSError`.

## Control Flow
Each wrapper checks required inputs, creates ctypes buffers or integers, calls the corresponding C function with `device.fileno()`, raises `OSError` on non-zero return, and returns Python values such as nonce bytes, boolean success, or `(data, response_signature)`.

## Dependencies
It depends on Python `ctypes`, `os`, a built `dbc_library.so` in the current directory, and a caller-provided open device file.

## Integration Points
Imported by `dbc_cli.py` for command-line operations and by `test_dbc.py` for unit/integration tests.

## Risks
The shared library path is relative, so imports fail if run from the wrong directory. Message constants are one-element tuples to satisfy wrapper checks; callers must pass the expected tuple form. `buf.value` truncates at NUL bytes for nonce/signature data, which can be risky for arbitrary binary buffers.

## Test/Build Signals
Importing the module after building `dbc_library.so` is the first signal. Full runtime tests require `/dev/dbc` and suitable platform state.
