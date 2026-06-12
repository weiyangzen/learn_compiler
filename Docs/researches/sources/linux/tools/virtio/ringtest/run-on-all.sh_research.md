# Research: sources/linux/tools/virtio/ringtest/run-on-all.sh

## Purpose
Utility script to run ringtest binaries across CPU combinations for broader benchmark coverage.

## Important APIs/data structures
Shell loop logic drives benchmark executables with CPU affinity arguments.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Enumerates available CPUs or CPU pairs, invokes the selected benchmark, and reports each run in sequence.

## Dependencies
Depends on POSIX shell, system CPU topology visibility, and built ringtest binaries.

## Integration points
Used after building ringtest to gather cross-CPU performance data.

## Risks
Results are host-specific and can be noisy without CPU isolation or stable frequency settings.

## Test/build signals
Successful execution means each selected benchmark exits cleanly across the CPU sweep.
