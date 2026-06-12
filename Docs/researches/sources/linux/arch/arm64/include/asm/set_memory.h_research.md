# Research: sources/linux/arch/arm64/include/asm/set_memory.h

## Purpose
This header declares arm64 memory-attribute update helpers for direct-map validity changes and memory encryption/decryption state management.

## Important APIs/data structures
Important exports are `can_set_direct_map()`, `set_memory_valid()`, `set_direct_map_invalid_noflush()`, `set_direct_map_default_noflush()`, `set_direct_map_valid_noflush()`, `kernel_page_present()`, `set_memory_encrypted()`, and `set_memory_decrypted()`.

## Control flow
There is no executable logic in the header. It establishes which operations exist on arm64 and aliases `can_set_direct_map` as an architecture hook.

## Dependencies
It depends on `asm/mem_encrypt.h` and `asm-generic/set_memory.h`, plus the expected `struct page` and address types from surrounding MM headers.

## Integration points
Core memory attribute modification code, direct-map manipulation, confidential-computing or memory-encryption features, and debug/mapping-management code all use these declarations.

## Risks
These APIs change live kernel mappings, so implementation/ABI mismatches are high impact even though the header is declarative. The split between “noflush” helpers and fully synchronized paths is especially sensitive because callers must understand when TLB/cache maintenance happens.

## Test/build signals
Build validation comes from configs enabling mem_encrypt or direct-map manipulation. Runtime validation comes from successful page validity toggles, encrypted/decrypted transitions, and correct `kernel_page_present()` reporting.
