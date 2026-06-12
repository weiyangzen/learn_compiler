# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/global_func_dead_code.c

## Purpose
Tests freplace attachment behavior for global subprograms that survive or are removed by dead-code elimination.

## Important APIs/Data Structures
Uses `verifier_global_subprogs.skel.h`, `freplace_dead_global_func.skel.h`, `bpf_program__set_autoload()`, `bpf_program__set_attach_target()`, `bpf_program__set_log_buf()`, and verifier log text.

## Control Flow
The test loads a target skeleton with a good global-subprogram case enabled, obtains the target program FD, loads a freplace program targeting `global_good`, then opens a second freplace skeleton targeting `global_dead`, expects load failure, and checks the verifier log for the missing-subprogram message.

## Dependencies
Requires freplace support, verifier global subprogram handling, skeletons generated from matching BPF sources, and a sufficiently large log buffer.

## Integration Points
Covers libbpf attach-target resolution against verifier-retained BPF subprogram names.

## Risks
Verifier diagnostic text is part of the assertion and may change. Dead-code elimination behavior must match the target BPF program's compiled form.

## Test/Build Signals
Passing signals are successful target load, successful freplace load for `global_good`, failed load for `global_dead`, and log containing `Subprog global_dead doesn't exist`.
