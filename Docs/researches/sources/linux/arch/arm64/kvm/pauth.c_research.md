# Research: sources/linux/arch/arm64/kvm/pauth.c

## Purpose
This file provides narrow pointer-authentication emulation for nested virtualization return paths, specifically guest-hypervisor `ERETAA` and `ERETAB`. It runs in the KVM EL2 context and validates the guest EL2 `ELR_EL2` against the guest's IA/IB keys before KVM resumes the next privilege level.

## Important APIs/data structures
- `kvm_auth_eretax(struct kvm_vcpu *vcpu, u64 *elr)`: public entry point that authenticates the trapped `ERETAx` target and returns the canonical or corrupted return address.
- `compute_pac(...)`: temporarily installs the guest instruction-auth key into the host APGA key slot, executes `PACGA`, then restores the host key.
- `compute_pac_mask(...)`, `compute_bottom_pac(...)`, `effective_tbi(...)`: derive which bits in the pointer hold PAC payload versus canonical/tag bits from guest `TCR_EL2`.
- `to_canonical_addr(...)`, `corrupt_addr(...)`: normalize a signed address for comparison or produce the architecturally visible failure pattern.
- `struct ptrauth_key`: used to shuttle guest IA/IB keys and restore the host APGA key.

## Control flow
- `kvm_auth_eretax()` reads guest `SCTLR_EL2`, `ELR_EL2`, and trapped ESR state.
- It determines whether the trap corresponds to `ERETAA` or `ERETAB`, and bails out early if the corresponding `EnIA`/`EnIB` bit is disabled.
- It fetches the guest IA or IB key from the emulated sysreg state.
- It computes the PAC mask from guest address-size and top-byte-ignore configuration, canonicalizes the address, and recomputes the PAC with `compute_pac()`.
- If the PAC bits match, it returns success and rewrites `*elr` to the canonical address.
- On mismatch, it either corrupts the canonical address with architected error bits when `PAuth2` is absent, or XORs with the recomputed PAC when `PAuth2` is available.

## Dependencies
- KVM vCPU sysreg helpers such as `vcpu_read_sys_reg()`, `__vcpu_sys_reg()`, `kvm_vcpu_get_esr()`, and `vcpu_el2_e2h_is_set()`.
- Arm pointer-auth helpers from `<asm/pointer_auth.h>`, especially `__ptrauth_key_install_nosync()`.
- Raw sysreg accessors for `APGAKEY*`, `SP_EL1`, and barriers (`isb()`).
- ESR decoders such as `esr_iss_is_eretab()`.

## Integration points
- Called from nested exception-return emulation when a guest hypervisor executes `ERETAA` or `ERETAB`.
- Relies on the guest sysreg state already being synchronized into KVM's vCPU context.
- Returns only the authenticated target; exception injection policy is deliberately left to the caller.

## Risks
- The file explicitly assumes EL2 execution and an `ERETAx`-only use case; reuse elsewhere would be incorrect.
- `compute_bottom_pac()` hardcodes address-size limits and notes TTST/LVA/LVA2 are not yet modeled.
- The implementation temporarily installs keys in hardware and disables preemption, so incorrect call context would risk corrupt host execution state.
- Failure handling diverges slightly from pseudocode by treating PAC equality as sufficient, which is pragmatic but worth remembering when comparing to the architecture manual.

## Test/build signals
- Build-time signals are the Arm pointer-auth and sysreg definitions included here; failure would surface as missing architecture support.
- Behavioral confidence should come from nested virtualization tests that trap `ERETAA`/`ERETAB` with valid and invalid PACs, with and without guest `PAuth2`.
- Distinct paths worth exercising are `EnIA`/`EnIB` disabled, tagged versus untagged addresses, and `E2H`/non-`E2H` TBI selection.
