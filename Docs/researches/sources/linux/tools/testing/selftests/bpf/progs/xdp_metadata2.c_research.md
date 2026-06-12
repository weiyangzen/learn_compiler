# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_metadata2.c

## Purpose
This freplace program verifies that calling an XDP metadata kfunc from a replacement of `rx` is safe. It is a focused crash/regression guard rather than a packet-processing program.

## Important APIs/Data Structures
It declares `bpf_xdp_metadata_rx_hash` as a kfunc and a global `called` counter. The program is attached with `SEC("freplace/rx")`.

## Control Flow
`freplace_rx` initializes local hash and type variables, calls the metadata hash kfunc, increments `called`, and returns `XDP_PASS` regardless of kfunc result.

## Dependencies
It depends on freplace attachment to a target named `rx`, `vmlinux.h`, `xdp_metadata.h`, and XDP metadata kfunc support.

## Integration Points
This object is paired with another object that provides the original `rx` program, typically `xdp_metadata.c`. Userspace can confirm replacement execution by reading `called`.

## Risks
The program requires a compatible replacement target signature. If metadata kfunc availability changes, load may fail before the crash-regression behavior is tested.

## Test/Build Signals
Expected signal is successful freplace load and `called` incrementing when the replacement program runs.
