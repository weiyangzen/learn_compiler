# Research: sources/linux/include/asm-generic/kvm_para.h

## Purpose
Provides generic paravirtual KVM hooks and feature-query defaults for architectures without KVM para support.

## Important APIs/Data Structures
- Inline functions: `kvm_check_and_clear_guest_paused`, `kvm_arch_para_features`, `kvm_arch_para_hints`, `kvm_para_available`.

## Control Flow
Callers enter through the inline helpers (`kvm_check_and_clear_guest_paused()`, `kvm_arch_para_features()`, `kvm_arch_para_hints()`, `kvm_para_available()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<uapi/asm-generic/kvm_para.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Virtualization hooks must keep stub behavior cheap for non-virtualized builds while matching hypervisor calling conventions when enabled.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Virtualized boot tests with and without the relevant hypervisor configuration verify both real hooks and stubs.
