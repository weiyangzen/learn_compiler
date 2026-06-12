# Research: sources/linux/arch/arm64/kvm/stacktrace.c

## Purpose
This file implements backtrace dumping for the arm64 KVM nVHE hypervisor. It supports both non-protected nVHE, where the host can directly unwind hypervisor stacks from EL1, and protected KVM, where EL2 records a stack trace into a shared buffer that the host later prints.

## Important APIs/data structures
- `kvm_nvhe_dump_backtrace(unsigned long hyp_offset)`: public entry point that selects the protected or non-protected dump strategy.
- Stack-range helpers: `stackinfo_get_hyp()`, `stackinfo_get_overflow()`, and their kernel-VA equivalents.
- Address translation helpers: `kvm_nvhe_stack_kern_va()` and `kvm_nvhe_stack_kern_record_va()`.
- `unwind_next()` and local `unwind(...)`: adapt generic frame-record unwinding to nVHE stack addresses.
- `struct kvm_nvhe_stacktrace_info`: per-CPU shared metadata containing saved FP/PC and stack bases.
- Optional `pkvm_stacktrace` per-CPU buffer under `CONFIG_PKVM_STACKTRACE`.

## Control flow
- `kvm_nvhe_dump_backtrace()` checks `is_protected_kvm_enabled()` and dispatches to `hyp_dump_backtrace()` or `pkvm_dump_backtrace()`.
- In non-protected mode, `hyp_dump_backtrace()` builds a stack list for the hyp and overflow stacks, initializes an unwind state from the saved FP/PC, and repeatedly unwinds frame records.
- `unwind_next()` converts hypervisor-private frame-pointer addresses into kernel virtual addresses before calling the generic frame-record unwinder.
- Each frame is symbolized by `kvm_nvhe_dump_backtrace_entry()`, which masks tags, adds the supplied hypervisor offset, applies KASLR offset, and logs `%pB`.
- In protected mode, `pkvm_dump_backtrace()` simply iterates the shared saved-PC buffer until a zero terminator and prints each entry. If stacktrace support is not compiled in, it emits a clear error line instead.

## Dependencies
- nVHE stacktrace metadata and helper APIs from `<asm/stacktrace/nvhe.h>`.
- Per-CPU nVHE symbol accessors such as `this_cpu_ptr_nvhe_sym(...)`.
- Generic unwinder support via `unwind_next_frame_record()` and `kvm_nvhe_unwind_init()`.
- KVM logging and protected-mode detection helpers.

## Integration points
- Used during KVM/hypervisor failure diagnostics rather than guest execution.
- Depends on EL2 having recorded stack base and FP/PC state into shared per-CPU structures.
- In protected mode, integrates with the optional EL2-side stacktrace buffer population logic compiled under `CONFIG_PKVM_STACKTRACE`.

## Risks
- Address translation is specific to the flexible private VA range used by nVHE stacks; changes in stack mapping strategy must update this code.
- Non-protected unwinding assumes frame-record integrity and direct host access to hyp stack pages.
- Protected-mode backtraces degrade to a single error message when `CONFIG_PKVM_STACKTRACE` is absent.

## Test/build signals
- Build signals are presence of nVHE stacktrace support and, optionally, `CONFIG_PKVM_STACKTRACE`.
- Runtime validation involves triggering controlled nVHE diagnostics in protected and non-protected modes and confirming symbolized traces print with expected start/end banners.
- Failures to convert stack addresses or empty protected-mode buffers would show up as truncated or missing traces.
