# Research: sources/linux/arch/x86/kernel/head32.c

## Purpose
Provides the C half of early 32-bit x86 kernel bring-up. It performs platform-specific early setup, sanitizes boot parameters, optionally tears down the temporary initrd mapping, and builds the initial low-memory page tables that the assembly startup code enables.

## Important APIs/Data Structures
- `i386_start_kernel()` is the first C entry point for the boot CPU after the 32-bit assembly prologue.
- `i386_default_early_setup()` initializes subarchitecture hooks in `x86_init` for resource reservation and IO-APIC ID setup.
- `mk_early_pgtbl_32()` creates the early identity and `PAGE_OFFSET` mappings and records `_brk_end` / `max_pfn_mapped` for later setup.
- `init_map()` is the core page-table filler that emits PTEs and higher-level entries for either PAE or non-PAE layouts.
- Under `CONFIG_MICROCODE_INITRD32`, `zap_early_initrd_mapping()` and the `initrd_*` globals track and later tear down the temporary initrd mapping.

## Control Flow
The boot path enters `i386_start_kernel()`, installs early IDT handlers, loads early microcode, removes any temporary early-initrd mapping, initializes the CR4 shadow and sanitized boot params, applies platform quirks, selects a subarchitecture-specific setup callback, and finally jumps into `start_kernel()`. Before that handoff, the assembly code calls `mk_early_pgtbl_32()`, which computes the linear-map coverage needed for the kernel image plus page tables, writes identity and high mappings into the initial page tables, records the highest mapped PFN and next free brk address, and optionally extends the mapping over a 32-bit microcode initrd while remembering which entries must later be cleared.

## Dependencies
Depends on generic start-kernel infrastructure, memblock and setup headers, x86 early-boot descriptors, page-table definitions, microcode loading, and subarchitecture helpers from `x86_init`. It is entered from `head_32.S` and relies on symbols such as `__brk_base`, `boot_params`, and the statically allocated initial page tables defined there.

## Integration Points
This file is the bridge from the 32-bit assembly bootstrap into normal generic kernel initialization. Its page-table builder feeds the assembly startup path, and its early C setup arranges enough architecture state for `start_kernel()` to take over.

## Risks
Early paging mistakes here can make the kernel image, boot params, or initrd unreachable before the rest of MM is online. The temporary initrd cleanup path is configuration-specific and would be easy to get wrong because it edits the very page tables used during first-stage boot.

## Test/Build Signals
Build signals are the PAE/non-PAE compile-time branches and successful linkage against the assembly-defined tables. Runtime signals are successful transition into `start_kernel()`, valid sanitized boot parameters, and absence of early faults while mapping or unmapping the initrd window.
