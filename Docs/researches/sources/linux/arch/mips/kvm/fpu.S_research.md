# Research: sources/linux/arch/mips/kvm/fpu.S

## Purpose
This assembly file provides the low-level save/restore helpers for guest FPU state. It is the leaf implementation behind the higher-level FPU ownership code in `mips.c`.

## Important APIs/Data Structures
- `__kvm_save_fpu` stores guest floating-point register state into the `struct kvm_vcpu_arch` FPU area using `VCPU_FPR*` offsets.
- `__kvm_restore_fpu` reloads that state from memory back into hardware registers.
- `__kvm_restore_fcsr` writes the saved `VCPU_FCR31` value back into FCSR.
- The implementation uses CP0 `Status.FR` to decide whether odd-numbered double registers are architecturally valid as independent 64-bit registers.

## Control Flow
- Both save and restore helpers begin by reading `CP0_STATUS` and shifting it to test `Status.FR`.
- If `FR=1`, odd double registers `$f1`, `$f3`, ... `$f31` are saved or restored explicitly.
- The even-numbered doubles are always processed, because they are meaningful in both FR modes.
- `__kvm_restore_fcsr` is a minimal helper that loads the cached FCSR value and performs `ctc1`.

## Dependencies
- Depends on offset definitions from `asm/asm-offsets.h` and register naming headers such as `asm/fpregdef.h` and `asm/regdef.h`.
- Called from the FPU lifecycle code in `mips.c`, especially `kvm_own_fpu()`, `kvm_lose_fpu()`, and the guest reentry path that restores FCSR.

## Integration Points
- `mips.c` uses these helpers to lazily own or release the FPU on behalf of a guest VCPU.
- The exact instruction offsets in `__kvm_restore_fcsr` are part of a contract with `kvm_mips_csr_die_notify()` in `mips.c`, which steps over a faulting `ctc1` when guest cause bits intentionally provoke an FP exception.

## Risks
- The FR-mode split is essential; saving or restoring the wrong register layout would corrupt guest FP state silently.
- The die-notifier dependency on the `ctc1` instruction offset makes even small instruction scheduling changes risky.
- This code assumes hardware FPU availability when invoked; misuse outside the guarded paths in `mips.c` would fault.

## Test/Build Signals
- There are no local self-tests; correctness is signaled by stable guest FP register state across exits and reentries.
- The strongest negative signal is spurious FP exceptions during `__kvm_restore_fcsr`, which `mips.c` explicitly expects and filters in one narrow case.
