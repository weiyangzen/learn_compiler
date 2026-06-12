# Research: sources/linux/tools/crypto/ccp/test_dbc.py

## Purpose
`test_dbc.py` is a unittest suite for the Dynamic Boost Control Python/C wrappers and kernel device behavior.

## Important APIs/Data Structures
It defines `invalid_param`, `system_is_secured()`, a base `DynamicBoostControlTest`, and test classes for unsupported systems, invalid ioctls, invalid signatures, and unfused systems. It uses constants and functions from `dbc.py`.

## Control Flow
Each test class skips when platform prerequisites do not match. Unsupported-system tests expect `/dev/dbc` absence. Invalid ioctl tests use optional `ioctl_opt` to generate bad ioctl numbers/structures. Secured-system tests assert invalid signatures fail with expected errno values. Unfused-system tests establish identity, query limits, set/revert fmax and power caps, and verify unimplemented graphics mode commands fail.

## Dependencies
It depends on Python unittest, ctypes, glob, fcntl, optional `ioctl_opt`, `dbc.py`, `dbc_library.so`, `/dev/dbc`, and sysfs CCP `fused_part`.

## Integration Points
The tests exercise both wrapper-layer validation and kernel DBC ioctl behavior, making them the main regression signal for the ccp DBC tools.

## Risks
Tests are hardware- and firmware-state dependent. Some tests mutate power/frequency caps and then revert them, so failures mid-test may leave changed state. `system_is_secured()` assumes a matching sysfs glob exists.

## Test/Build Signals
Run with `python3 test_dbc.py` after building `dbc_library.so`. Expected results depend on whether the system is unsupported, fused, or unfused; skipped tests are normal on nonmatching hardware.
