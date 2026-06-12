# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_fwft.c

## Purpose
Implements the SBI FWFT extension for per-vCPU firmware feature toggles, with KVM state-register support for migration/save-restore of FWFT configuration.

## Important APIs/data structures
- `struct kvm_sbi_fwft_feature`: describes a FWFT feature’s ID, register layout, support probe, reset, set, and get hooks.
- `features[]`: concrete implementation table, currently including misaligned-exception delegation and pointer-masking PMLEN on RV64.
- `struct kvm_sbi_fwft_config` in the vCPU FWFT state tracks support, enablement, and lock flags.
- `kvm_sbi_ext_fwft_handler()`, `kvm_sbi_ext_fwft_init()/deinit()/reset()`, and state register callbacks.

## Control flow
- Init allocates one config entry per implemented feature and probes hardware support.
- Guest SBI `SET`/`GET` first validate that the feature is defined, implemented, supported, and enabled, then delegate to feature-specific callbacks.
- ONE_REG state interfaces expose three words per supported feature: enabled flag, lock flags, and current value.
- Reset clears lock bits and invokes each feature’s reset hook to restore architectural defaults.

## Dependencies
- CPU feature detection via `misaligned_traps_can_delegate()`, `riscv_isa_extension_available()`, and CSR access (`HEDELEG`, `HENVCFG`).
- SBI/KVM register layout definitions from `asm/kvm_vcpu_sbi_fwft.h`.

## Integration points
- Registered as the `SBI_EXT_FWFT` handler in the central SBI registry.
- Migration/save-restore paths use the state register subtype `KVM_REG_RISCV_SBI_FWFT`.
- The implementation directly mutates `vcpu->arch.cfg` fields later consumed when the vCPU is loaded.

## Risks
- Hardware support probing for pointer masking writes live CSRs and assumes probing side effects are benign.
- Lock semantics are guest-visible ABI; mishandling `SBI_FWFT_SET_FLAG_LOCK` changes contract behavior.
- Feature register numbering is derived from `offsetof()` into a public state struct, so layout drift would break userspace expectations.

## Test/build signals
- Build signals are RV32/RV64 conditionals and optional SMNPM support.
- Runtime signals include guest FWFT `SET`/`GET` success, immediate CSR-visible effect for non-ONE_REG calls, and stable state register enumeration for supported features only.
