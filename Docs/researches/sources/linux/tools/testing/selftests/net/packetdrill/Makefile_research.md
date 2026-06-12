# Research: sources/linux/tools/testing/selftests/net/packetdrill/Makefile

## Purpose
This Makefile registers packetdrill TCP script tests with kselftest and declares the helper files needed to run them.

## Important APIs/Data Structures
`TEST_INCLUDES` contains `defaults.sh`, `ksft_runner.sh`, `set_sysctls.py`, and `ktap_helpers.sh`. `TEST_PROGS := $(wildcard *.pkt)` exposes every packetdrill script in the directory as a kselftest program.

## Control Flow
Make expands the wildcard packetdrill scripts, then includes `../../lib.mk` for standard kselftest install/run behavior.

## Dependencies
It depends on the kselftest make infrastructure and on the local runner/default/sysctl helpers being installed with the `.pkt` files.

## Integration Points
Each `.pkt` file can use `ksft_runner.sh`, `defaults.sh`, and `set_sysctls.py` to run under packetdrill with KTAP-compatible output.

## Risks
The wildcard means any local `.pkt` file is automatically included. Missing helper installation breaks scripts that assume relative paths.

## Test/Build Signals
Good signals are installed helper files and kselftest discovering the packetdrill `.pkt` programs through `TEST_PROGS`.
