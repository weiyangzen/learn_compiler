# Research: sources/linux/tools/crypto/ccp/dbc_cli.py

## Purpose
`dbc_cli.py` is a command-line interface for AMD PSP Dynamic Boost Control operations exposed by `dbc.py`.

## Important APIs/Data Structures
It defines `ERRORS` for user-friendly errno messages and `messages` mapping CLI names to DBC parameter tuples. CLI commands are `get-nonce`, `get-param`, `set-param`, and `set-uid`.

## Control Flow
The script parses arguments, validates device, signature file, UID file, and numeric data, opens the device, dispatches to the requested `dbc.py` function, and prints either returned data/signatures or mapped error messages.

## Dependencies
It depends on Python argparse/binascii/os/errno, the local `dbc.py` binding, `dbc_library.so`, and `/dev/dbc` or a supplied device path.

## Integration Points
This is the user-facing wrapper over the native DBC ioctl library. It shares constants and behavior with the test suite through `dbc.py`.

## Risks
Binary output is displayed with Python's bytes string representation from `binascii.hexlify()`. File length checks enforce exact signature and UID sizes. Invalid get/set message pairings are caught by name prefix checks, which depend on the message naming convention.

## Test/Build Signals
CLI smoke tests can cover argument validation without hardware. Real command tests require a supported device and valid or intentionally invalid signatures.
