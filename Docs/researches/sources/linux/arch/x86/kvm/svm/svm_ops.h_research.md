# Research: sources/linux/arch/x86/kvm/svm/svm_ops.h

## Purpose
`svm_ops.h` wraps a small set of AMD SVM instructions in fault-tolerant inline helpers. It provides the low-level instruction glue used by the SVM backend to execute `CLGI`, `STGI`, `INVLPGA`, and `VMSAVE` while routing unexpected faults into KVM’s spurious-fault handler.

## Important APIs and data structures
- Macro families `svm_asm`, `svm_asm1`, and `svm_asm2`: emit inline assembly using `asm goto` plus exception-table fixups. On fault, control transfers to `kvm_spurious_fault()`.
- `clgi()`: clears the guest-interrupt flag through the SVM `CLGI` instruction.
- `stgi()`: sets the guest-interrupt flag through `STGI`.
- `invlpga(unsigned long addr, u32 asid)`: invalidates a guest TLB entry tagged by address and ASID using `INVLPGA`.
- `vmsave(unsigned long pa)`: saves state to a VMCB or host-save area using `VMSAVE`; the comment documents why a physical address is passed as `unsigned long` instead of `hpa_t`.

## Control flow
- Callers invoke the inline helpers directly from hot-path C code, especially guest entry/exit preparation and TLB maintenance in `svm.c`.
- Each helper expands to a one-instruction asm block with an extable entry. Normal execution returns immediately after the instruction.
- If the instruction faults unexpectedly, the exception table redirects control to the local `fault:` label, which calls `kvm_spurious_fault()` and avoids letting a raw fault escape from the helper.

## Dependencies
- `linux/compiler_types.h` for inlining/annotation support.
- Local `x86.h` for `kvm_spurious_fault()` and asm support macros such as `_ASM_EXTABLE`.
- CPU support for SVM instructions; these wrappers are only valid in code paths where SVM hardware availability was already established.

## Integration points
- `svm.c` uses `vmsave()` during host/guest state management and `invlpga()` for guest virtual-address TLB invalidation.
- The header complements `vmenter.S`: assembly handles `VMRUN`/`VMLOAD`/`VMSAVE` on the deepest hot path, while this header exposes callable wrappers for C code that still needs SVM opcodes.
- Hyper-V and nested-SVM paths indirectly benefit because the same helpers are used regardless of whether the current guest is bare, nested, or enlightened.

## Risks
- These wrappers are intentionally tiny, so misuse at the call site is the main hazard: they do not validate CPU mode, operand correctness, or higher-level synchronization.
- The extable-based fault path prevents crashes but also means some low-level failures collapse into the generic `kvm_spurious_fault()` handling, which can obscure root cause without additional tracing.
- Address-size semantics are subtle for `VMSAVE`; the comment warns that even though the target is physically addressed, the consumed register width follows effective address size.

## Test/build signals
- Build-time signals come from successful inline asm expansion and symbol availability; this header is sensitive to architecture-specific assembler and macro definitions.
- Runtime signals are indirect: successful guest entry/exit and TLB invalidation depend on these helpers behaving correctly, while unexpected instruction faults are funneled into `kvm_spurious_fault()`.
- There are no standalone logs or tests in this header; validation is embedded in the stability of the SVM backend’s hot paths.
