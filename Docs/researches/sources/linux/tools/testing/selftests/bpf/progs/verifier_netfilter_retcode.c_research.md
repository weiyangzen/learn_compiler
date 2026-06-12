# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_netfilter_retcode.c

## Purpose
This file checks verifier enforcement of allowed netfilter BPF return codes. Netfilter programs must return known verdict values in the accepted range, not arbitrary context-derived scalars.

## Important APIs/Data Structures
The fixture uses `SEC("netfilter")` and naked assembly. It defines return-value constants implicitly through the tested values: `0` for drop and `1` for accept. There are no maps or helpers.

## Control Flow
The first program loads an unknown value from the context into `R0` and exits, expecting rejection because the return code is not known. The second and third programs return constants `0` and `1` and succeed. The fourth returns constant `2` and fails because it is outside `[0, 1]`.

## Dependencies
The test depends on netfilter program type return-range enforcement and verifier scalar constant tracking at program exit.

## Integration Points
It integrates directly with the netfilter BPF verifier contract. The expected diagnostics are used by the selftest harness to verify exit-state checking.

## Risks
If netfilter expands the allowed return-code set, this file must be updated. Diagnostic wording around unknown versus out-of-range returns is also a maintenance point.

## Test/Build Signals
The expected failures are `R0 is not a known value` and `R0 has smin=2 smax=2 should have been in [0, 1]`. Constant `0` and `1` programs should load successfully.
