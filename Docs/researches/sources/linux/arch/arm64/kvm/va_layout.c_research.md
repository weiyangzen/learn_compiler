# Research: sources/linux/arch/arm64/kvm/va_layout.c

## Purpose
This file computes and applies the EL2 virtual-address layout used by the arm64 KVM hypervisor. It derives the tagged hypervisor VA scheme, initializes the hyp VA-to-PA offset, rewrites relocation entries that must point to hyp addresses, and patches alternative instruction sequences that materialize hyp addresses or hardened vector branches.

## Important APIs/data structures
- Global layout state:
  `tag_lsb`, `tag_val`, `va_mask`.
- `kvm_hyp_va_bits()`: returns the effective hypervisor VA width.
- `kvm_compute_layout()`: chooses the tag format and initializes `hyp_physvirt_offset`.
- `kvm_apply_hyp_relocations()`: converts `.hyp.reloc` entries from kernel-image VAs to hyp VAs.
- `kvm_update_va_mask()`: alternative-patching callback that emits the address-translation instruction sequence or NOPs it out.
- `kvm_patch_vector_branch()`: patches a 4-instruction sequence to branch to the hardened hyp vector.
- Internal helpers:
  `__early_kern_hyp_va()`, `init_hyp_physvirt_offset()`, `compute_instruction()`.

## Control flow
- Boot/setup flow:
  `kvm_compute_layout()` chooses a tag bit pattern that avoids the idmap region, derives the mask of kernel-linear bits, optionally randomizes spare tag bits, and computes the EL2-owned phys/virt offset.
- Relocation flow:
  `kvm_apply_hyp_relocations()` walks the linker-generated relocation table, resolves each target through the linear alias, rewrites the stored value to the corresponding hyp VA, and leaves the patched value in place for EL2-only accesses.
- Alternative patch flow:
  `kvm_update_va_mask()` checks whether VHE makes translation unnecessary or whether the tag is zero; otherwise it decodes source/destination registers from the original instructions and synthesizes the right masking/rotate/add sequence.
- Spectre-hardening vector patch flow:
  `kvm_patch_vector_branch()` computes the target hyp vector VA, preserves vector slot selection via PC bits, skips the preamble, and writes a `movz`/`movk` materialization sequence.

## Dependencies
- Memory and address helpers: `asm/memory.h`, `asm/kvm_mmu.h`, `linux/memblock.h`.
- Alternative patching and instruction synthesis: `asm/alternative.h`, `asm/insn.h`.
- Randomization: `linux/random.h`.
- KVM hyp symbols and globals such as `__hyp_text_start`, `__hyp_idmap_text_start`, `__hyp_reloc_begin/end`, `hyp_physvirt_offset`, `__kvm_hyp_vector`.

## Integration points
- Runs during early arm64 KVM/hyp initialization before normal VM execution.
- Couples the kernel linear mapping to the EL2 private VA space, which is fundamental for nVHE hypervisor execution.
- Alternative patch callbacks are consumed by the arm64 alternatives framework rather than called directly by generic KVM runtime code.

## Risks
- Address-tag computation must avoid overlap with idmap space and preserve access to all required kernel memory. Errors here can break EL2 execution catastrophically and very early.
- The relocation walker assumes linker-generated metadata correctness; malformed relocation entries would rewrite arbitrary pointers.
- The instruction patchers depend on exact instruction counts (`BUG_ON(nr_inst != 5/4)`) and on decoding the original register operands correctly.

## Test/build signals
- Build signal: this file is tightly tied to arm64 alternative patching, hyp relocation sections, and KVM hyp symbols; linker or symbol regressions show up quickly.
- Boot signal: failures generally surface during early KVM/hyp bring-up rather than during late VM execution.
- Configuration signal: behavior changes with `CONFIG_RANDOMIZE_BASE`, VHE availability, and Spectre V3A mitigation support.
