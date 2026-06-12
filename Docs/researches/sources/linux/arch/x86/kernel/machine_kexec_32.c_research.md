# Research: sources/linux/arch/x86/kernel/machine_kexec_32.c

## Purpose
This file implements the x86_32 machine-specific transition code for kexec. It prepares a minimal page table environment and executable control page for the relocation stub, then performs the no-return handoff into the next kernel.

## Important APIs/data structures
- Page-table lifecycle:
  - `machine_kexec_alloc_page_tables()`
  - `machine_kexec_prepare_page_tables()`
  - `machine_kexec_free_page_tables()`
- `load_segments()`: reloads visible segment registers before invalidating descriptor tables.
- Main hooks:
  - `machine_kexec_prepare()`
  - `machine_kexec_cleanup()`
  - `machine_kexec()`
- Uses `image->arch.{pgd,pmd0,pmd1,pte0,pte1}` and the `page_list[]` handoff array for relocation stub inputs.

## Control flow
Preparation marks the control code page executable, allocates zeroed page-table pages, and maps the control page at both its kernel virtual address and physical identity mapping so the relocation stub can transition safely. Cleanup reverses the executable mapping and frees the page tables. During `machine_kexec()`, the kernel optionally saves processor state for `kexec_jump`, disables interrupts and hardware breakpoints, possibly restores legacy IRQ mode, copies the relocation stub into the control page, populates the page-list array with control-page, page-table, and swap-page addresses, force-loads segments, invalidates GDT and IDT, and finally invokes the relocation stub with the image head, page-list pointer, start address, PAE flag, and preserve-context flag.

## Dependencies
- Generic kexec image/control-page allocation.
- x86 paging helpers, segment constants, IO-APIC restore helpers, and hardware breakpoint disable support.
- Optional `CONFIG_X86_PAE` and `CONFIG_KEXEC_JUMP`.

## Integration points
- Provides the architecture callbacks used by generic kexec on 32-bit x86.
- Depends on an external `relocate_kernel` stub and the shared `struct kimage` contract.

## Risks
- `machine_kexec()` cannot fail or allocate; any missing preparation is fatal once entered.
- The handoff sequence assumes segment reload and descriptor invalidation ordering is correct before jumping into relocation code.
- PAE/non-PAE distinctions affect the page table layout and relocation arguments.

## Test/build signals
- Build coverage requires x86_32 kexec support.
- Runtime validation includes successful kexec and `kexec_jump` transitions, especially with PAE enabled.
- Control-page executable permissions and correct relocation invocation are the key architecture-specific signals.
