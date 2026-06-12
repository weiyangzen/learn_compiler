# Research: sources/linux/arch/s390/include/asm/kvm_para.h

## Purpose
Implements the s390 KVM paravirtual hypercall ABI using DIAG `0x500` and declares the architecture’s minimal paravirtual feature model.

## Important APIs/data structures
The file generates `__kvm_hypercall0..6()` and `kvm_hypercall0..6()` through `GENERATE_KVM_HYPERCALL_FUNC`. It also provides `kvm_para_available()`, `kvm_arch_para_features()`, `kvm_arch_para_hints()`, and `kvm_check_and_clear_guest_paused()`.

## Control flow
Each generated wrapper binds arguments to fixed ABI registers (`r1` for number, `r2-r7` for parameters), executes `diag 2,4,0x500`, and returns the result from `r2`. The public wrapper also bumps `diag_stat_inc(DIAG_STAT_X500)` before invoking the raw call.

## Dependencies
Depends on the UAPI KVM paravirt definitions and on `asm/diag.h` for diagnosis accounting. The ABI description in comments is part of the contract.

## Integration points
Used by paravirtual s390 guests and common KVM paravirt callers that route to arch hypercall helpers. The header also advertises that KVM paravirtualization is always considered available on s390.

## Risks
Hypercall register assignment must stay exact; even a small inline-assembly constraint bug would break the ABI. The file also deliberately reports zero feature bits and hints, so future capability growth has to update this contract carefully.

## Test/build signals
Signals include successful guest builds using paravirt hooks and working DIAG `0x500` hypercalls under KVM. Because the feature functions return constant values, ABI correctness matters more than broad logic coverage.
