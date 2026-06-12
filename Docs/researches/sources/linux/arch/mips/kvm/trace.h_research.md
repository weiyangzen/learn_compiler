# Research: sources/linux/arch/mips/kvm/trace.h

## Purpose
This header defines the KVM/MIPS tracepoint schema. It gives names and payload layouts to guest entry/exit, hardware-register access, auxiliary FPU/MSA state transitions, ASID/GuestID changes, and guest-mode-change events.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(kvm_transition)` and its `DEFINE_EVENT` expansions create `kvm_enter`, `kvm_reenter`, and `kvm_out`.
- `TRACE_EVENT(kvm_exit)` records guest exit reasons, keyed by symbolic constants such as `KVM_TRACE_EXIT_TLBMISS_LD`, `KVM_TRACE_EXIT_WAIT`, and `KVM_TRACE_EXIT_HC`.
- `TRACE_EVENT(kvm_hwr)` records COP0 or RDHWR register accesses with symbolic register decoding macros.
- `TRACE_EVENT(kvm_aux)` records FPU/MSA save/restore/enable/disable/discard transitions.
- `TRACE_EVENT(kvm_asid_change)`, `TRACE_EVENT(kvm_guestid_change)`, and `TRACE_EVENT_FN(kvm_guest_mode_change)` capture address-space and guest-context transitions.
- `kvm_trace_guest_mode_change`, `kvm_guest_mode_change_trace_reg()`, and `kvm_guest_mode_change_trace_unreg()` provide the registration hook used by the optional function-style tracepoint.

## Control Flow
- As a trace header, it does not execute logic itself, but it encodes how runtime code packages data into trace events.
- Symbol tables convert numeric exit reasons, COP0 operations, register IDs, and auxiliary-state enums into readable trace output.
- The `TRACE_EVENT_FN(kvm_guest_mode_change)` form ties tracepoint enable/disable to registration callbacks, allowing the rest of the subsystem to track whether that expensive event is active.

## Dependencies
- Depends on `linux/tracepoint.h` and the trace generation include convention (`TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, `trace/define_trace.h`).
- Reaches into `struct kvm_vcpu` and guest COP0 accessor helpers for fields like PC, EPC, BadVAddr, Status, and Cause.
- Registration callbacks are implemented in `mips.c`.

## Integration Points
- Included with `CREATE_TRACE_POINTS` from `mips.c`, which instantiates the tracepoint definitions.
- Referenced across the KVM/MIPS sources via helpers like `trace_kvm_exit()` and `trace_kvm_aux()`.
- The symbolic exit reason taxonomy mirrors the exit-dispatch logic and emulation paths in `mips.c` and `emulate.c`.

## Risks
- The trace reason enumerations and symbolic tables must stay aligned with the actual exit-dispatch logic; drift would make traces misleading.
- Some events read multiple guest CP0 fields when enabled, so highly detailed tracing can perturb performance-sensitive paths.
- Because this header exposes architecture semantics to tracing tools, renaming or renumbering events would break observability assumptions.

## Test/Build Signals
- Successful compilation with `CREATE_TRACE_POINTS` in `mips.c` is the main build signal.
- Runtime trace collection should show entry, exit, auxiliary-state, and guest-mode events with decoded symbolic names rather than raw integers.
