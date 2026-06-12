# Research: sources/linux/arch/riscv/kernel/efi.c

## Purpose
Implements RISC-V-specific EFI runtime memory mapping and permission adjustment.

## Important APIs/Data Structures
- `efimem_to_pgprot_map(efi_memory_desc_t *md)` chooses initial kernel page protections.
- `efi_create_mapping(struct mm_struct *mm, efi_memory_desc_t *md)`.
- `efi_set_mapping_permissions(struct mm_struct *mm, efi_memory_desc_t *md, bool ignored)` with callback `set_permissions()`.

## Control Flow
During EFI mapping setup, the code derives an initial protection class from the descriptor type and EFI RO/XP/RP/WP attributes, creates one page mapping at a time for the descriptor range, then later revisits runtime code/data descriptors to enforce read-only or execute-prohibit bits on already page-mapped ranges using `apply_to_page_range()`.

## Dependencies
Uses generic EFI descriptors, architecture page-table helpers, and PTE manipulation helpers.

## Integration Points
Hooks into the generic EFI runtime mapping flow for this architecture and relies on page-table primitives shared with the rest of the MMU code.

## Risks
- RISC-V maps one page at a time here, so large runtime regions magnify any performance or correctness issue in page iteration.
- Permission transitions assume the range was previously mapped down to PTE granularity.

## Test/Build Signals
- Only relevant on EFI-enabled builds and boots.
- Successful runtime service calls with correct executable/non-executable behavior are the practical runtime signal.
