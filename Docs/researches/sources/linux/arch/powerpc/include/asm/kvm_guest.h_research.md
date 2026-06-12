# Research: sources/linux/arch/powerpc/include/asm/kvm_guest.h

## Purpose
Exposes a minimal PowerPC-side query for whether the current kernel is running as a KVM guest. It is intentionally tiny so guest-aware fast paths can branch on a jump label without pulling in broader KVM internals.

## Important APIs/Data Structures
The key API is `is_kvm_guest()`. Depending on configuration, it either consults the static branch `kvm_guest` declared via `DECLARE_STATIC_KEY_FALSE`, or falls back to a hardcoded `false`. The stub branch also declares `check_kvm_guest()` as always returning zero.

## Control Flow
Runtime control flow is a simple static-branch check when `CONFIG_KVM_GUEST` is enabled; otherwise all callers observe false and no guest-specific path is taken. The static key allows patched fast-path behavior after guest detection completes elsewhere.

## Dependencies
Dependencies are `linux/jump_label.h` and the broader guest-detection initialization code that defines and toggles the `kvm_guest` key. The stub path depends only on normal C inlining.

## Integration Points
Integration points include paravirtual feature probing in `kvm_para.h` and any guest-specific performance or capability checks elsewhere in the architecture code.

## Risks
Risk is small but important: using `is_kvm_guest()` too early, before static-key setup reflects the real environment, can produce misleading behavior. The stubbed `check_kvm_guest()` also signals that some callers must tolerate a no-op implementation.

## Test/Build Signals
Build signals are just `CONFIG_KVM_GUEST` on and off. Runtime validation should confirm static-key activation on KVM guests and verify that host/native kernels stay on the false fast path.
