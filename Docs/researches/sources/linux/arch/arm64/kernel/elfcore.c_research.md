# Research: sources/linux/arch/arm64/kernel/elfcore.c

## Purpose
This file extends arm64 ELF core dumps with Memory Tagging Extension metadata. It adds one extra ELF program header per MTE-enabled VMA and emits per-page tag storage alongside normal memory dump content.

## Important APIs and Data Structures
- `for_each_mte_vma(...)`: macro that iterates only `VM_MTE` VMAs when the system supports MTE.
- `mte_vma_tag_dump_size()`: computes the tag payload size for a dumped VMA.
- `mte_dump_tag_range()`: saves tag bytes for each dumped page and emits them into the coredump stream.
- `elf_core_extra_phdrs()`, `elf_core_write_extra_phdrs()`: advertise extra `PT_AARCH64_MEMTAG_MTE` program headers.
- `elf_core_extra_data_size()`, `elf_core_write_extra_data()`: size and write the actual extra payload.
- Uses `struct coredump_params` and `struct core_vma_metadata` from the generic coredump layer.

## Control Flow
Core-dump generation first asks how many extra program headers are needed. `elf_core_extra_phdrs()` counts VMAs marked `VM_MTE`. `elf_core_write_extra_phdrs()` then writes one `PT_AARCH64_MEMTAG_MTE` header per such VMA, with `p_filesz` sized to the dumped pages' tag storage and `p_memsz` set to the VMA span.

When writing payloads, `elf_core_write_extra_data()` walks the same VMA set and calls `mte_dump_tag_range()`. That helper iterates page by page, obtains a dump page through `get_dump_page()`, skips zero-page-equivalent holes or untagged pages by emitting zero-filled holes via `dump_skip()`, lazily allocates one tag-storage buffer, saves tags with `mte_save_page_tags()`, and emits them with `dump_emit()`.

## Dependencies
- Generic coredump and ELF core infrastructure.
- Arm64 MTE helpers such as `system_supports_mte()`, `page_mte_tagged()`, `mte_allocate_tag_storage()`, and `mte_save_page_tags()`.
- VMA metadata prepared elsewhere in the coredump path.

## Integration Points
- Adds architecture-specific note/data segments to standard ELF core dumps.
- Consumers such as debuggers or postmortem analysis tools need to understand `PT_AARCH64_MEMTAG_MTE` to reconstruct allocation tags.
- Depends on the dump layer's page acquisition and sparse-output helpers (`dump_emit`, `dump_skip`).

## Risks
- The extra data size is proportional to dumped page count, so large tagged address spaces can noticeably expand core files.
- Missing page tables and untagged executable-only mappings are silently represented as zero tags, which is correct but may surprise tooling expecting every page to have tag bytes.
- If temporary tag-storage allocation fails mid-dump, the MTE augmentation stops and the core dump write path returns failure for that portion.

## Test/Build Signals
- Entire feature is gated on `system_supports_mte()` and `VM_MTE` metadata.
- No initcalls or standalone tests here; it is exercised only during core dump generation on MTE-capable systems.
- Useful runtime signal is presence of `PT_AARCH64_MEMTAG_MTE` segments and the expected extra payload size in generated core files.
