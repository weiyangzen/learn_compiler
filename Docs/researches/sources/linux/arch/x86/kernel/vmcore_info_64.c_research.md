# Research: sources/linux/arch/x86/kernel/vmcore_info_64.c

## Purpose
This file contributes x86_64-specific vmcore metadata needed by crash dump tools to reconstruct address-space and memory-encryption state.

## Important APIs/data structures
- `arch_crash_save_vmcoreinfo()`: sole entry point.
- Metadata emitters: `VMCOREINFO_NUMBER()`, `VMCOREINFO_SYMBOL()`, `VMCOREINFO_LENGTH()`, and `vmcoreinfo_append_str()`.

## Control flow
- The function snapshots `sme_me_mask` into a local `sme_mask`.
- It records `phys_base`, `init_top_pgt`, `pgtable_l5_enabled()`, optional NUMA `node_data`, current `kaslr_offset()`, `KERNEL_IMAGE_SIZE`, and the SME mask.

## Dependencies
- Generic vmcore info support, x86 setup definitions, page-table state, KASLR helpers, and SME memory-encryption state.

## Integration points
- This metadata feeds crash dump tools that need page-table root location, physical load base, 5-level paging state, KASLR displacement, and memory-encryption bit semantics.
- The 64-bit path extends the simpler 32-bit vmcore metadata with address-randomization and encryption details.

## Risks
- Stale or mismatched values would break offline dump interpretation, especially for encrypted memory or KASLR-adjusted kernels.
- Because values are recorded at crash-info generation time, the correctness of helper functions like `kaslr_offset()` matters directly to tooling.

## Test/build signals
- Configuration-dependent note content varies with NUMA and active SME/KASLR/5-level paging support.
- Validation is primarily through inspecting vmcore notes in crash dumps rather than standalone runtime logging.
