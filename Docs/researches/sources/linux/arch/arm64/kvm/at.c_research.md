# Research: sources/linux/arch/arm64/kvm/at.c

## Purpose
This file emulates Arm64 address-translation instructions (`AT*`) for guests and nested guests. It can use a fast hardware-assisted path when the host can temporarily install guest MMU context, and a slow software page-table walk when hardware results are insufficient or unavailable. It also computes PAR_EL1 results, permission outcomes, and combined stage-1/stage-2 memory attributes.

## Important APIs/data structures
- `struct s1_walk_info` and `struct s1_walk_result` are the core state carriers for software stage-1 page-table walks. They accumulate translation regime, granule, address-size, permission, table attribute, and failure metadata.
- `fail_s1_walk()` normalizes fault recording, including whether the failure arose from stage-1 page-table-walk-through-stage-2 (`ptw`/`s2`).
- `setup_s1_walk()` derives walk parameters from guest sysregs (`TCR*`, `TTBR*`, `SCTLR*`, `HCR_EL2`, `TCR2`, `PIR`, `POR`) and validates address size, granule, LPA/LPA2, PAN, and MMU-disabled cases.
- `walk_s1()` performs the software descriptor walk, including nested stage-2 translation of guest page tables, descriptor reads, AF updates through atomic swaps, and output-address assembly.
- `struct mmu_config`, `__mmu_config_save()`, and `__mmu_config_restore()` capture host EL1/EL2 MMU registers so the fast path can temporarily install guest translation state safely.
- Entry points are `__kvm_at_s1e01()`, `__kvm_at_s1e2()`, `__kvm_at_s12()`, `__kvm_translate_va()`, `__kvm_find_s1_desc_level()`, and `__kvm_at_swap_desc()`.

## Control flow
- AT emulation begins by determining the applicable translation regime through `compute_translation_regime()`, which interprets the trapped opcode against guest `E2H`/`TGE` state.
- The fast EL1/EL0 path `__kvm_at_s1e01_fast()` takes `kvm->mmu_lock`, optionally snapshots host MMU registers, installs guest stage-1 and stage-2 context, switches `HCR_EL2` back to the guest view, executes the real `AT` instruction via `__kvm_at()`, reads `PAR_EL1` if successful, restores host HCR/MMU state, and returns a PAR value with `F` set if it could not produce a conclusive answer.
- `__kvm_at_s1e01()` consumes that fast-path result. Permission or access faults reported directly by hardware are treated as authoritative; any other fast-path failure falls back to `handle_at_slow()`.
- `handle_at_slow()` performs `setup_s1_walk()`, executes `walk_s1()` under `kvm->srcu`, computes effective permissions with direct/indirect/hierarchical/overlay logic, converts permission failures into ESR fault codes, and finally synthesizes `PAR_EL1` with `compute_par_s1()`.
- `__kvm_at_s1e2()` handles guest-EL2 translations by temporarily adjusting `HCR_EL2` so EL2 stage-1 can be evaluated, then falls back to the same slow walk when needed.
- `__kvm_at_s12()` composes an EL1/EL0 stage-1 translation with nested stage-2 translation through `kvm_walk_nested_s2()`, combines memory attributes and shareability with `compute_par_s12()`, and writes the final `PAR_EL1`.
- The descriptor update path in `walk_s1()` may set `PTE_AF`. It uses `kvm_swap_s1_desc()` and `__kvm_at_swap_desc()` to perform an atomic compare-and-swap against guest memory; `-EAGAIN` forces the caller to restart the walk if another agent updated the PTE concurrently.

## Dependencies
- Guest memory reads and slot translation come from generic KVM helpers such as `kvm_read_guest()`, `gfn_to_memslot()`, `gfn_to_hva_memslot_prot()`, and `mark_page_dirty_in_slot()`.
- Nested stage-2 consultation depends on `kvm_walk_nested_s2()` and `struct kvm_s2_trans`.
- Feature detection relies on KVM-exposed ID register helpers like `kvm_has_feat()`, `kvm_has_feat_enum()`, `kvm_has_s1pie()`, `kvm_has_s1poe()`, and CPU capability checks such as `cpus_have_final_cap()`.
- Atomic descriptor replacement uses architecture-specific instruction sequences for LSUI, LSE atomics, or LL/SC loops, with privileged user access enable/disable helpers.

## Integration points
- Trap handlers elsewhere in arm64 KVM call `__kvm_at_s1e01()`, `__kvm_at_s1e2()`, or `__kvm_at_s12()` when guests execute `AT` system instructions that must be emulated.
- Nested virtualization uses the same walk engine for both guest address translation and for locating S1 descriptor levels via `__kvm_find_s1_desc_level()`.
- The file writes guest-visible results back through `vcpu_write_sys_reg(vcpu, ..., PAR_EL1)`, so its outputs directly affect guest architectural behavior.
- Dirty logging and memory-slot writeback are tied into descriptor AF updates through `mark_page_dirty_in_slot()`, linking address-translation emulation with guest memory accounting.

## Risks
- The fast path depends on temporarily replacing host MMU context while interrupts are disabled and `mmu_lock` is held. Any incomplete restore path would be catastrophic for the host.
- Architectural corner cases are dense: LPA2, 52-bit PA, PAN3, S1PIE/S1POE, nested S2-on-S1 page-table walks, big-endian descriptors, and MMU-disabled semantics are all modeled here. Small logic bugs can produce architecturally plausible but wrong `PAR_EL1` values.
- Atomic AF setting can race with concurrent guest PTE updates. The code handles this with `-EAGAIN`, but callers must preserve retry behavior to avoid false faults or lost AF updates.
- Combining stage-1 and stage-2 memory attributes is feature-dependent, especially around `HCR_FWB`, device memory, and MTE permission bits; regressions may only surface under specific hardware feature mixes.

## Test/build signals
- Build/runtime specialization depends on CPU feature caps like `ARM64_HAS_TCR2`, `ARM64_HAS_S1PIE`, `ARM64_HAS_LSUI`, and `ARM64_HAS_LSE_ATOMICS`.
- The file encodes many architectural invariants with `BUG()`, `WARN_ON_ONCE()`, and explicit errno returns such as `-EFAULT`, `-ENOENT`, `-EPERM`, `-EACCES`, and `-EAGAIN`.
- Successful slow-path descriptor updates mark pages dirty, which is a useful observable side effect when validating AF-setting behavior.
- The split between fast and slow paths is explicit and testable: any non-permission non-access `PAR_EL1.F` result from the fast path should trigger software emulation.
