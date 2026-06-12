# Research: sources/linux/tools/testing/selftests/net/ovpn/test-symmetric-id-float.sh

## Purpose
This wrapper sets `OVPN_SYMMETRIC_ID=1` and `OVPN_FLOAT=1` before sourcing `test.sh`. Its purpose is to reuse the shared harness while selecting symmetric peer IDs combined with floating transport addresses.

## Important APIs/Data Structures
The only API surface is environment variables exported before sourcing the underlying script. No functions are defined locally.

## Control Flow
Bash evaluates the variable assignments, then `source` imports the target test script in the same shell. All traps, KTAP plan setup, stage execution, and cleanup are inherited from the sourced script.

## Dependencies
It depends on the sourced test file, `common.sh`, `ovpn-cli`, the kernel `ovpn` module, peer files, JSON fixtures, and the ordinary OpenVPN selftest toolchain.

## Integration Points
The Makefile lists this wrapper in `TEST_PROGS`, so kselftest can run the same scenario under a distinct protocol, cipher, ID, float, or MTU configuration.

## Risks
Because it uses `source`, variable names and traps share the caller shell with the target script. A typo in an environment knob would silently run the default scenario or select the wrong JSON fixture.

## Test/Build Signals
Pass/fail signals are the KTAP stages from the sourced test script. There is no independent build output for this wrapper.
