# Research: sources/llvm-project/bolt/lib/Rewrite/ExecutableFileMemoryManager.cpp

## Purpose

`ExecutableFileMemoryManager.cpp` adapts JITLink allocation to BOLT's executable-file rewrite model. Instead of allocating memory only for execution, it allocates buffers for linked sections, copies JITLink block contents into them, and registers or updates corresponding `BinarySection` records in `BinaryContext` so BOLT can write the linked contents into the output file.

## Important APIs and Data Structures

- `orderedSections(jitlink::LinkGraph &G)` returns sections sorted by JITLink ordinal.
- `sectionAlignment()` derives a section's alignment from its first ordered block.
- `sectionName()` normalizes JITLink section names, stripping the Mach-O segment prefix from `Segment,Section`.
- `SectionAllocInfo` stores allocated address, size, and alignment.
- `AllocInfo` owns all allocated section buffers and frees them with `deallocate_buffer()`.
- `BOLTInFlightAlloc` implements `ExecutableFileMemoryManager::InFlightAlloc`.
- `ExecutableFileMemoryManager::updateSection()` maps a JITLink section to a BOLT `BinarySection`.
- `allocate()` allocates all non-empty sections, copies block bytes or zero-fill data, and updates JITLink mutable block contents.
- `deallocate()` releases finalized `AllocInfo` records.

## Control Flow

Allocation starts by sorting link graph sections and skipping empty ones. Each non-empty section receives a fresh aligned buffer sized by `JITLinkLinker::sectionSize()`. `updateSection()` classifies the section as code, read-only data, writable data, or debug/note data, then registers it in `BinaryContext`.

For the first linked object, debug sections are registered as note sections before objects are considered fully loaded. Symbol tables, string tables, empty names, and relocation sections are skipped unless they are code. Subsequent loaded objects receive `.bolt.extra.N` suffixes on ELF or instrumentation-specific `I` prefixes on Mach-O. If a generated section conflicts with an original input section, the original section is renamed with the original-section prefix and the new section is registered under an internal prefix while keeping the desired output name.

After section registration, `allocate()` lays out blocks in address order, aligns each block offset, fills zero-fill blocks with zeroes or copies content bytes, and points each block at the mutable allocated content. Finalization transfers ownership of the allocation record to JITLink; deallocation deletes the recovered `AllocInfo`.

## Dependencies

The file depends on `ExecutableFileMemoryManager.h`, `JITLinkLinker.h`, `RewriteInstance.h`, JITLink section and block APIs, LLVM memory allocation helpers, and `BinaryContext` section registration APIs. It also relies on BOLT naming prefixes configured by the caller.

## Integration Points

`JITLinkLinker` uses this memory manager when linking emitted BOLT objects and instrumentation runtime objects. The registered `BinarySection` section IDs allow later mapping from JITLink sections back to BOLT sections. Mach-O and ELF naming branches make this a central bridge between object linking and final file rewriting.

## Risks

Section naming is format-sensitive, especially Mach-O's normalized `Segment,Section` form and the hard-coded list of expected instrumentation sections. The allocator assumes non-empty sections have at least one block and that the first ordered block's alignment is representative. Skipped `.symtab`, `.strtab`, and `.rela.*` sections are intentional, but unexpected metadata in those sections would not be registered. Lifetime correctness depends on `FinalizedAlloc` handles being deallocated by the linker destructor.

## Test and Build Signals

Tests should link objects with code, read-only data, writable data, zero-fill blocks, debug sections, duplicate section names, and multiple loaded objects. Mach-O tests should verify segment stripping and instrumentation prefixes. Runtime debug logs under `efmm` should show allocated sections, output names, sizes, alignments, and section IDs. Build signals include compatibility with JITLink memory manager interfaces.
