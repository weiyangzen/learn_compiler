# Research: sources/linux/arch/s390/kvm/sigp.c

## Purpose
This file emulates SIGP inter-processor communication orders for s390 guests, including status queries, external/emergency calls, stop operations, prefix changes, sense-running, and selected partial-execution handling.

## Important APIs/Data Structures
The main external entry points are `kvm_s390_handle_sigp()` and `kvm_s390_handle_sigp_pei()`. Internal helpers implement specific orders such as `__sigp_sense()`, `__sigp_external_call()`, `__sigp_stop()`, `__sigp_stop_and_store_status()`, `__sigp_set_prefix()`, `__sigp_store_status_at_addr()`, and `__sigp_sense_running()`. The file builds `struct kvm_s390_irq` payloads for injected SIGP-related interrupts.

## Control Flow
`kvm_s390_handle_sigp()` first rejects SIGP from problem state, checks whether the order should be delegated directly to userspace, decodes the parameter register, emits a tracepoint, and dispatches either to `__sigp_set_arch()` or `handle_sigp_dst()`. `handle_sigp_dst()` locates the destination VCPU, rejects most orders as busy when stop/restart work is still pending, increments per-order statistics, and either injects an interrupt or returns status-code bits in the caller’s register. `kvm_s390_handle_sigp_pei()` handles the narrow partial-execution case for external calls to a waiting destination by waking the target and completing the order.

## Dependencies
The implementation depends on KVM VCPU lookup, interrupt injection helpers, stop/restart pending-state helpers, guest-memory status-store helpers, tracepoints, and facility checks from the common s390 KVM layer. It also encodes architecture-specific SIGP condition-code and status-bit semantics from `<asm/sigp.h>`.

## Integration Points
This file is reached from privileged-instruction interception and updates `kvm_run` only indirectly through standard register/PSW state. It integrates with userspace for `user_sigp` guests, with interrupt delivery for external/emergency/stop requests, and with prefix and unloaded-status helpers implemented elsewhere in the KVM s390 code.

## Risks
SIGP semantics are ordering-sensitive. The busy checks that block non-reset orders while stop/restart is pending are important to prevent guests from observing impossible state transitions. Another risk is mixing host-handled and userspace-handled orders inconsistently, which could skew guest statistics or status codes.

## Test/Build Signals
There is no file-local test harness. Runtime coverage comes from SMP guest behavior, boot/restart flows, stop/store-status sequences, and userspace-managed SIGP configurations. Tracepoints in `trace.h` are the clearest execution signal for order routing and PEI handling.
