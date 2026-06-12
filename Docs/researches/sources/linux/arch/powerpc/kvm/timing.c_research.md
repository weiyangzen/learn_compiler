# Research: sources/linux/arch/powerpc/kvm/timing.c

## Purpose
Implements optional KVM exit-timing accounting for PowerPC guests and exposes the collected per-exit statistics through a debugfs file.

## Important APIs/Data Structures
The public APIs are `kvmppc_init_timing_stats()`, `kvmppc_update_timing_stats()`, and `kvmppc_create_vcpu_debugfs_e500()`. The implementation updates arrays in `vcpu->arch` such as `timing_count_type`, min/max/sum accumulators, and timestamps. `kvm_exit_names[]` maps exit-type indices to readable labels for debugfs output.

## Control Flow
Initialization zeros counters under `vcpu->arch.exit_timing_lock` and seeds sentinel values. `kvmppc_update_timing_stats()` records the previous host-exit duration and guest-runtime duration once a full exit/enter cycle exists, delegating accumulation and overflow diagnostics to `add_exit_timing()`. The debugfs file uses seq_file callbacks: open binds the vCPU, read formats the table in microseconds, and write accepts a single `c` byte to clear the stats.

## Dependencies
Depends on `timing.h`, KVM host structures, debugfs, seq_file, and timebase helpers such as `tb_ticks_per_usec`. It is compiled only when `CONFIG_KVM_EXIT_TIMING` is enabled.

## Integration Points
The macros and inline helpers in `timing.h` are the caller-facing side; this file supplies the backing implementation and the debugfs hook that e500mc installs through its ops table. Generic emulation code marks exit categories that this file later aggregates.

## Risks
The statistics are simple accumulators, so very long runtimes can wrap sums despite the diagnostic prints. Timing quality depends on correct surrounding code updating `timing_exit`, `timing_last_enter`, and `last_exit_type`; this file trusts that external bookkeeping. Because the lock is per-vCPU and coarse, heavy sampling/debugfs access can perturb measurement slightly.

## Test/Build Signals
Build signals are the exported functions and the `timing` debugfs node creation. Runtime validation should verify counter reset, monotonically increasing counts for known exits, and sane guest-time vs host-exit distributions under `CONFIG_KVM_EXIT_TIMING`.
