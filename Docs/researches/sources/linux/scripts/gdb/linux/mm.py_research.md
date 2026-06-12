# Research: sources/linux/scripts/gdb/linux/mm.py

## Purpose
`mm.py` implements Linux memory-address conversion helpers for GDB. It translates among PFNs, physical addresses, virtual addresses, `struct page *`, and kernel symbols for x86_64 and arm64 targets.

## Important APIs/Data Structures
`page_ops` selects an architecture backend. `x86_page_ops` and `aarch64_page_ops` expose `pfn_to_page`, `page_to_pfn`, `virt_to_phys`, `virt_to_page`, `page_address`, `page_to_phys`, `sym_to_pfn`, and `pfn_valid`. GDB commands registered by the file include `lx-pfn_to_page`, `lx-page_to_pfn`, `lx-page_address`, `lx-page_to_phys`, `lx-virt_to_phys`, `lx-virt_to_page`, `lx-sym_to_pfn`, and `lx-pfn_to_kaddr`.

## Control Flow
Each command parses a single argument, creates the selected `page_ops().ops` backend, performs one conversion, and prints the result. Backend initialization derives architecture constants, sparsemem section sizing, vmemmap base, kernel address ranges, NUMA sizing, and KASAN tag handling. `pfn_valid()` checks section bounds, section flags, and subsection maps.

## Dependencies
The file depends on GDB symbols such as `mem_section`, `page_offset_base`, `vmemmap_base`, `phys_base`, `memstart_addr`, `_text`, and `_end`; it also depends on `linux.constants` generated config values and `linux.utils` type helpers.

## Integration Points
Memory helpers are reused by `page_owner.py`, `slab.py`, and `vmalloc.py`. The commands provide direct debugger entry points for manual inspection.

## Risks
Only `CONFIG_SPARSEMEM_VMEMMAP` is supported. Architecture-specific constants are inferred from kernel config and live symbols, so mismatched debug info, KASAN tagging, arm64 VA-size variants, or x86 vmalloc layout changes can produce incorrect conversions.

## Test/Build Signals
Validation requires GDB attached to x86_64 or arm64 kernels. Useful checks compare command output with kernel macros for known direct-map addresses, kernel symbols, valid/invalid PFNs, and `struct page` values.
