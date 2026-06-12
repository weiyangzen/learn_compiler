# Research: sources/linux/include/uapi/linux/kvm_para.h

## Purpose
This header defines the generic paravirtualized KVM hypercall contract shared by guest code and architecture-specific KVM paravirt implementations.

## Important APIs/data structures
- Hypercall return constants include `KVM_ENOSYS`, `KVM_EFAULT`, `KVM_EINVAL`, `KVM_E2BIG`, `KVM_EPERM`, and `KVM_EOPNOTSUPP`.
- Hypercall numbers include feature discovery (`KVM_HC_FEATURES`), CPU kick/yield (`KVM_HC_KICK_CPU`, `KVM_HC_SCHED_YIELD`), clock pairing, IPI sending, GPA range mapping, and legacy architecture-specific calls.
- The actual callable helpers are expected from `asm/kvm_para.h`, including `kvm_hypercall0...`, `kvm_arch_para_features`, and `kvm_para_available`.

## Control flow
Guest-side code includes this generic header, then the architecture header supplies the calling convention. A guest checks paravirtual availability/features and issues numbered hypercalls; the host returns either success or one of the KVM-specific error values.

## Dependencies
It depends on architecture-specific `<asm/kvm_para.h>` and error-number definitions visible through that environment.

## Integration points
The header integrates guest kernels or low-level users with KVM host services without going through device ioctls. It pairs with architecture KVM paravirtualization code and with host hypercall handlers identified by the numeric `KVM_HC_*` namespace.

## Risks
The generic header intentionally does not define the calling ABI, so consumers must not assume a cross-architecture register convention. Hypercall numbers are ABI and cannot be reused. Error constants mix KVM-local values and Linux errno-derived values, so callers need to treat them as hypercall return codes, not direct syscall results.

## Test/build signals
Build coverage comes from architecture headers providing the expected helpers. Runtime signals include paravirtual feature probes, hypercall selftests, and guest boot tests on KVM-enabled architectures.
