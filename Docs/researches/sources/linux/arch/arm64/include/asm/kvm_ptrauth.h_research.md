# Research: sources/linux/arch/arm64/include/asm/kvm_ptrauth.h

## Purpose
Provides the save/restore machinery for arm64 guest pointer-authentication keys across KVM world switches, in both assembly and C helper form.

## Important APIs/Data Structures
Key interfaces are the assembler macros `ptrauth_save_state`, `ptrauth_restore_state`, `ptrauth_switch_to_guest`, `ptrauth_switch_to_hyp`, the offset helper `PTRAUTH_REG_OFFSET()`, and the C macro `ptrauth_save_keys(ctxt)` built from `__ptrauth_save_key()`.

## Control Flow
In assembly, the macros read or write the five architectural pointer-auth key pairs in a fixed order using the CPU context offset layout. The switch macros first patch out entirely if address authentication is unavailable, then at runtime check `HCR_EL2.API|APK` to see whether the guest actually uses ptrauth before restoring guest keys or saving them back and reinstating host keys. The C helper offers the host-side equivalent snapshot into a `kvm_cpu_context`.

## Dependencies
Depends on `asm/sysreg.h`, `CONFIG_ARM64_PTR_AUTH`, KVM CPU-context field offsets, and HCR_EL2 policy bits defined in KVM headers.

## Integration Points
Used in KVM EL2 world-switch assembly and host save/restore paths whenever guests are allowed to use address or generic pointer authentication.

## Risks
Key-order or offset drift can leak authentication keys between host and guest or corrupt unrelated context slots. Because these macros sit in the low-level world-switch path, failures are likely to appear as impossible control-flow corruption in guest or host execution.

## Test/Build Signals
Signals are successful pointer-auth-enabled guest runs, stable context switches with ptrauth exposed, and passing KVM selftests that exercise pointer-authenticated guest code.
