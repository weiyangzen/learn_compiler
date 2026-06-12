# Research: sources/linux/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.c

## Purpose
User-space negative test ensuring sched_ext kfuncs are denied outside sched_ext BPF program contexts.

## Important APIs/Data Structures
Uses generated `non_scx_kfunc_deny` skeleton and `struct scx_test` registration.

## Control Flow
Run opens the skeleton and attempts to load it. A load success is treated as failure; expected load failure returns pass. Any opened skeleton is destroyed.

## Dependencies
Depends on libbpf skeleton generation and verifier enforcement of kfunc program-type restrictions.

## Integration Points
Registered as `non_scx_kfunc_deny` in the sched_ext runner.

## Risks
The test does not inspect the verifier log, so any load failure could satisfy it.

## Test/Build Signals
Pass is skeleton load failure; build still requires the BPF object to compile.
