# Research: sources/linux/arch/arm64/kvm/handle_exit.c

## Purpose
This file is the main EL1/EL2 guest exit dispatcher for ARM64 KVM. It maps trapped exception classes to emulation, userspace exits, or nested reinjection, and also reports fatal nVHE hypervisor panics back to the host kernel.

## Important APIs/Data Structures
- `exit_handle_fn` and `arm_exit_handlers[]` form the exception-class dispatch table.
- Key handlers include `handle_hvc()`, `handle_smc()`, `kvm_handle_fpasimd()`, `kvm_handle_wfx()`, `kvm_handle_guest_debug()`, `kvm_handle_ptrauth()`, `kvm_handle_eret()`, `handle_other()`, `handle_trap_exceptions()`, `handle_exit()`, and `handle_exit_early()`.
- Panic reporting is handled by `nvhe_hyp_panic_handler()` and its helper printers.

## Control Flow
- `handle_exit_early()` handles pending SError cases before preemption becomes possible, including RAS-backed ESR extraction.
- `handle_exit()` strips the synthetic SError bit, switches on the architectural exit code, and either returns to the guest, routes to trap dispatch, or sets a userspace-visible failure reason.
- `handle_trap_exceptions()` first honors AArch32 condition-code suppression, then looks up an ESR EC-specific handler from `arm_exit_handlers[]`.
- Individual handlers either emulate locally, set `run->exit_reason`, inject `UNDEF`/SError, or forward the event to a nested hypervisor through `kvm_inject_nested_sync()`.
- `nvhe_hyp_panic_handler()` reconstructs a stable symbolized panic address from hyp and kernel offsets, reports BUG/CFI/UBSAN cases, dumps backtrace and instruction state, then panics the host.

## Dependencies
- Uses ARM ESR decoding, nested-virt helpers, timer helpers, debug monitor definitions, and KVM SMCCC handling.
- Includes `trace_handle_exit.h` with `CREATE_TRACE_POINTS` to emit exit-specific trace events.

## Integration Points
- Depends on nested-emulation logic in `emulate-nested.c` for forwarding SMC, debug, ERET, and feature-trap exits.
- Works with hyp-side exit fixup logic in `hyp/include/hyp/switch.h`, which prepares ESR/fault state before host-side `handle_exit()` runs.
- Userspace sees outputs through `struct kvm_run` exit reasons and debug payloads.

## Risks
- EC dispatch must stay aligned with architectural trap sources; missing handlers tend to degrade into `UNDEF` or internal error.
- The WFx timed-wakeup path mixes timer offsets with nested EL2 context rules and can mis-handle deadlines if offsets are wrong.
- Panic reporting intentionally reveals enough address information to debug after a fatal hyp failure; that tradeoff is explicit but sensitive.

## Test/Build Signals
- Tracepoints capture HVC, WFx, and other exit activity.
- Runtime checks use `WARN_ON_ONCE`, `kvm_pr_unimpl`, and explicit fail-entry reasons for illegal exception returns or EL2 reset.
- No standalone unit tests exist here; system-level KVM trap handling, guest debug, nested-virt, and panic-path testing provide coverage.
