# Research: sources/linux/arch/powerpc/kvm/timing.h

## Purpose
Declares the exit-timing API and provides inline exit-accounting helpers that remain available even when full timing support is disabled.

## Important APIs/Data Structures
When `CONFIG_KVM_EXIT_TIMING` is enabled, the header declares `kvmppc_init_timing_stats()`, `kvmppc_update_timing_stats()`, `kvmppc_create_vcpu_debugfs_e500()`, and an inline `kvmppc_set_exit_type()`. It always provides `kvmppc_account_exit_stat()` and `kvmppc_account_exit()`, which update `vcpu->stat` counters for compile-time-known exit types.

## Control Flow
The header uses configuration guards to swap real declarations for no-op inline stubs when timing support is absent. Exit-accounting paths call `kvmppc_account_exit()`, which tags the last exit type and then increments a specific stat counter through a `switch` that is compile-time constrained by `BUILD_BUG_ON(!__builtin_constant_p(type))`.

## Dependencies
Depends on `linux/kvm_host.h` for `struct kvm_vcpu` and on the exit-type enumerations/stat fields defined in the wider PowerPC KVM code.

## Integration Points
Included by instruction/MMIO/MMU code that wants cheap exit categorization without caring whether full timing is enabled. `timing.c` is the backing implementation for the non-inline pieces under the config guard.

## Risks
The compile-time-constant requirement in `kvmppc_account_exit_stat()` is intentional but easy to misuse if a caller passes a non-constant expression. The explicit switch also means new exit types need header updates or they will not contribute to `vcpu->stat`.

## Test/Build Signals
The main build signal is successful compilation in both timing-enabled and timing-disabled configurations. Runtime signals are indirect through `vcpu->stat` counters and, when enabled, the debugfs implementation in `timing.c`.
