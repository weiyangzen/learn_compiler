# Research: sources/linux/arch/arm64/kvm/config.c

## Purpose
This file defines the feature-dependency model for arm64 KVM system registers, especially Fine-Grained Traps (FGT) and registers whose valid bits vary with the exposed virtual CPU feature set. It turns guest ID register state plus implementation-specific predicates into RES0/RES1 masks, computes FGU bitmaps, validates that the feature maps cover each register, and materializes per-vCPU trap register values on load.

## Important APIs/data structures
- `struct reg_bits_to_feat_map` describes how a bitmask depends on a feature. A mapping can point at ID-register fields, call custom predicate functions, or express unconditional RES0/RES1 behavior. Flags such as `CALL_FUNC`, `FORCE_RESx`, `MASKS_POINTER`, `AS_RES1`, `REQUIRES_E2H1`, `RES1_WHEN_E2H0`, and `RES1_WHEN_E2H1` change the interpretation.
- `struct reg_feat_map_desc` packages one register’s whole-register dependency (`feat_map`) with per-bit dependency entries (`bit_feat_map`).
- Macro families `NEEDS_FEAT*`, `FORCE_RES0`, `FORCE_RES1`, `DECLARE_FEAT_MAP`, and `DECLARE_FEAT_MAP_FGT` generate the static tables.
- The file contains large static maps for `HFGRTR_EL2`, `HFGWTR_EL2`, `HFGITR_EL2`, `HDFGRTR_EL2`, `HDFGWTR_EL2`, `HAFGRTR_EL2`, `HFGRTR2_EL2`, `HFGWTR2_EL2`, `HFGITR2_EL2`, `HDFGRTR2_EL2`, `HDFGWTR2_EL2`, `HCR_EL2`, `HCRX_EL2`, `SCTLR*`, `TCR2_EL2`, `MDCR_EL2`, `VTCR_EL2`, and ICH FGT registers.
- Custom predicates like `feat_nv2()`, `feat_rasv1p1()`, `feat_pauth()`, `feat_lpa2()`, `feat_vmid16()`, and many others encode cross-register or host-register conditions that are not reducible to one ID-field threshold.
- Exported/externally used helpers are `check_feature_map()`, `compute_fgu()`, `get_reg_fixed_bits()`, and `kvm_vcpu_load_fgt()`.

## Control flow
- Static tables define which bits exist only when corresponding architectural features are exposed to the guest. Many entries model entire groups of sysregs; some use host sysreg reads for details not represented in the guest ID JSON-like tables.
- `check_feature_map()` runs at init time and calls `check_reg_desc()` for each described register. This verifies that every non-RESx bit position is covered by the dependency map and logs undefined coverage gaps.
- For runtime computations, `idreg_feat_match()` tests whether a guest ID register field meets the minimum level encoded in a `reg_bits_to_feat_map`.
- `compute_resx_bits()` is the core reduction routine. It filters mapping entries by required/excluded flags, evaluates either forced behavior, callback predicates, or ID-register thresholds, then accumulates unsupported bits into RES0 or RES1 masks while honoring E2H-dependent polarity.
- `compute_reg_resx_bits()` extends that logic to an entire register: compute per-bit unsupported masks, add fixed mask-structure RES0/RES1 values for FGT registers, then apply register-existence rules so a wholly unsupported register becomes architecturally RES0 except where bits must remain RES1.
- `compute_fgu()` uses `compute_fgu_bits()` to aggregate unsupported-feature bits into `kvm->arch.fgu[group]`. These group values later act as guest trap-under-unsupported-feature masks.
- `kvm_vcpu_load_fgt()` is the runtime consumer. For each supported FGT register, it calls `__compute_fgt()` to merge architectural masks, unsupported-feature masks, and nested-guest overrides into the vCPU’s trap register image. Helper variants then enforce extra policy, such as trapping `ICC_IAFFIDR_EL1` reads unconditionally or working around Ampere-specific behavior.

## Dependencies
- The file depends on KVM’s guest ID-register model via `kvm->arch.id_regs[]` and helpers such as `kvm_has_feat()`, `kvm_has_feat_enum()`, and `kvm_has_pauth()`.
- It consumes many arm64 architectural register-field macros from `asm/sysreg.h` and KVM nested/emulation headers for register identifiers and mask definitions.
- Some predicates read host sysregs directly, for example `SMIDR_EL1`, `PMSIDR_EL1`, or `TRBIDR_EL1`, to reflect implementation details not encoded in guest-visible feature registers.
- Runtime FGT loading depends on `vcpu_fgt(vcpu, reg)` storage and on nested-state sysreg values from `__vcpu_sys_reg(vcpu, reg)`.

## Integration points
- `get_reg_fixed_bits()` is used by sysreg emulation/configuration code to determine which bits must read as RES0/RES1 for a given guest.
- `compute_fgu()` populates per-VM unsupported-feature masks that are later consumed during vCPU load.
- `kvm_vcpu_load_fgt()` is called from the vCPU load path in `arm.c`, so this file directly influences which sysreg accesses trap while a guest runs.
- The FGT mask snapshots are copied into nVHE symbol space by `kvm_hyp_init_symbols()` in `arm.c`, making this feature model part of both host and hyp worlds.

## Risks
- The static feature maps are large and hand-maintained. Missing a bit means guest-visible architectural behavior becomes undefined; `check_feature_map()` detects coverage gaps but only for the described RESx surface, not for semantic mistakes in predicates.
- Several predicates intentionally read host implementation registers and note that they should ideally consult a guest view if KVM later supports the corresponding feature more fully. That creates forward-compatibility risk for SME, SPE, MPAM/TRBE, and related features.
- E2H-conditioned RES1/RES0 behavior is subtle. Bugs in `REQUIRES_E2H1`, `RES1_WHEN_E2H0`, or `RES1_WHEN_E2H1` handling could expose impossible register states to guests or nested guests.
- `__compute_fgt()` merges nested guest values with unsupported-feature masks. If nesting semantics evolve, this merge policy could either over-trap or incorrectly allow register access.

## Test/build signals
- Initialization-time validation is explicit: `check_feature_map()` logs `kvm_err("Undefined ... behaviour")` when a register map does not cover its non-RESx bits.
- The file uses `WARN_ON_ONCE(1)` and `BUILD_BUG_ON(1)` in impossible/default branches, which are useful signals if enum coverage drifts.
- Runtime behavior is gated by CPU caps like `ARM64_HAS_FGT`, `ARM64_HAS_FGT2`, and `ARM64_HAS_GICV5_CPUIF`; these provide natural configuration matrices for testing.
- Because `kvm_vcpu_load_fgt()` is invoked on every vCPU load, trap-register contents can be validated indirectly by exercising sysreg accesses under different guest feature exposures and nested contexts.
