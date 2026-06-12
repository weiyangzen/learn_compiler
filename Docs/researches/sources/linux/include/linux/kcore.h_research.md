# Research: sources/linux/include/linux/kcore.h

## Purpose
`kcore.h` defines the registration structures and hooks for exposing kernel memory layout through `/proc/kcore`.

## Important APIs and Data Structures
`enum kcore_type` classifies regions as text, vmalloc, RAM, vmemmap, or user. `struct kcore_list` records a list node, address, size, and type. With `CONFIG_PROC_KCORE`, APIs include `kclist_add()` and `register_mem_pfn_is_ram()`.

## Control Flow
Code that owns a memory region registers it with `kclist_add()` during init. Optional PFN classification can be supplied through `register_mem_pfn_is_ram()`. Without `/proc/kcore`, `kclist_add()` is a no-op.

## Dependencies
The header assumes `struct list_head` is available through includer context or prior includes and uses init annotations when enabled.

## Integration Points
Memory management, vmalloc, architecture memory setup, and procfs kcore generation use these definitions to present an ELF-core-like view of kernel memory.

## Risks
Incorrect region type, address, or size can expose misleading or unsafe memory information through `/proc/kcore`. Disabled builds silently drop registrations.

## Test/Build Signals
Build signals include `CONFIG_PROC_KCORE` and non-proc-kcore configurations. Runtime signals include `/proc/kcore` region visibility and PFN RAM classification correctness.
