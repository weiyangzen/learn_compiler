# Research: sources/linux/arch/arm64/kvm/ptdump.c

## Purpose
This file provides debugfs-based page-table dumping for arm64 KVM stage-2 mappings, including both the primary VM stage-2 and nested shadow stage-2 MMUs. It is a diagnostic helper, not part of the guest execution fast path.

## Important APIs/data structures
- `struct kvm_ptdump_guest_state`: bundles the target MMU, parser state, address markers, and per-level formatting metadata.
- `stage2_pte_bits[]`: declarative permission/attribute table used to print stage-2 PTE state.
- `kvm_ptdump_guest_show()`: walks an MMU's stage-2 page tables and emits formatted ranges.
- `kvm_s2_ptdump_create_debugfs()`: creates top-level debugfs entries for the primary stage-2.
- `kvm_nested_s2_ptdump_create_debugfs()` and `kvm_nested_s2_ptdump_remove_debugfs()`: manage per-shadow-MMU debugfs files.
- Helper files `ipa_range` and `stage2_levels` expose geometry metadata.

## Control flow
- `kvm_s2_ptdump_create_debugfs()` installs debugfs files under the VM's debugfs directory and creates a `nested/` directory when nested virtualization is supported.
- Opening a dump file takes a safe reference on the owning `struct kvm`, allocates a parser state with `kvm_ptdump_parser_create()`, and binds a `single_open()` sequence file.
- `kvm_ptdump_guest_show()` initializes `ptdump_pg_state`, takes `kvm->mmu_lock` for writing, and walks the complete IPA range with `kvm_pgtable_walk()` using `kvm_ptdump_visitor()`.
- The visitor calls `note_page()` for each leaf entry, letting the generic ptdump formatter emit coalesced ranges with human-readable permissions.
- Close handlers free parser state and drop the VM reference.

## Dependencies
- Debugfs and seq_file infrastructure from the VFS.
- Generic Arm page-table dumping support from `<asm/ptdump.h>`.
- KVM pgtable walking and MMU locking helpers.
- Nested MMU metadata such as `mmu->tlb_vttbr`, `mmu->tlb_vtcr`, and `nested_stage2_enabled` for per-shadow filenames.

## Integration points
- Used by developers/operators inspecting KVM stage-2 state through debugfs.
- Nested MMU debugfs entries are created and removed from [nested.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/nested.c) when shadow MMUs are allocated or recycled.
- References VM state safely with `kvm_get_kvm_safe()` so dumps can race less dangerously with teardown.

## Risks
- Debug paths still take `mmu_lock` and walk the full IPA range, so large guests can incur noticeable diagnostic overhead.
- Nested dump filenames encode `VTTBR` and `VTCR`; any assumption that those are stable identifiers across shadow-MMU recycling should be made carefully.
- The code assumes `start_level < KVM_PGTABLE_LAST_LEVEL`; otherwise it warns and aborts parser creation.

## Test/build signals
- Build signals are successful compilation with debugfs, seq_file, and ptdump support.
- Runtime validation is straightforward: debugfs files should open, print sane level counts and IPA width, and survive VM lifetime transitions without leaking references.
- Nested virtualization testing should confirm shadow-MMU debugfs files appear/disappear as MMU contexts are allocated and recycled.
