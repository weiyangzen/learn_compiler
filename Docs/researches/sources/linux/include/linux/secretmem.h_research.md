# Research: sources/linux/include/linux/secretmem.h

## Purpose
This header declares helpers for identifying Linux secret memory mappings. It lets memory-management code and other kernel components recognize VMAs and address-space mappings created by the secretmem facility.

## Important APIs/Data Structures
Under `CONFIG_SECRETMEM`, it declares `secretmem_aops`, `secretmem_mapping()`, `vma_is_secretmem()`, and `secretmem_active()`. `secretmem_mapping()` compares an address space's `a_ops` pointer against `secretmem_aops`. When the feature is disabled, all helpers return `false`.

## Control Flow
Callers check whether a VMA or mapping is secret memory before applying behavior that differs from normal mappings. `secretmem_active()` gives a global feature-use signal. In disabled builds, the inline stubs make all checks fold away as false.

## Dependencies
The header relies on `struct address_space`, `struct address_space_operations`, and `struct vm_area_struct` from memory-management includes supplied by callers. Behavior is gated by `CONFIG_SECRETMEM`.

## Integration Points
It integrates secretmem with mm, page-cache/address-space handling, VMA inspection, and kernel paths that must avoid exposing or mishandling secret pages.

## Risks
The mapping check is pointer-identity based, so it depends on `secretmem_aops` being the unique operation table for those mappings. Callers must not use disabled-build stubs to infer runtime support on kernels built without the feature.

## Test/Build Signals
Build signals include clean compilation with and without `CONFIG_SECRETMEM`. Runtime signals include correct `vma_is_secretmem()` detection for secretmem mappings and no false positives for ordinary address spaces.
