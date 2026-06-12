# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_mapping.h

## Purpose
This header defines the HWASan shadow-memory mapping formula and declares address-space range globals. It is the shared source for translating application addresses to shadow tags and back.

## Important APIs/Data Structures
Key constants are `kShadowScale = 4` and `kShadowAlignment = 16`. Key functions are `GetShadowOffset`, `MemToShadow`, `ShadowToMem`, `MemToShadowSize`, `MemIsApp`, `MemIsShadow`, and `GetAliasRegionStart`. Range globals describe low/high memory and shadow regions.

## Control Flow
Inline mapping functions compute shadow addresses by shifting untagged application addresses and adding the dynamic shadow base. `MemIsShadow` checks inclusive low/high shadow ranges set during platform initialization.

## Dependencies
It includes sanitizer internal definitions and the internal HWASan interface for `__hwasan_shadow_memory_dynamic_address`.

## Integration Points
Access checks, allocator tagging, poisoning, reporting, dynamic shadow setup, and platform memory layout code all depend on these formulas.

## Risks
The scale and alignment constants must match compiler instrumentation and allocator granule logic. Incorrect range globals or shadow offset produce invalid memory accesses throughout the runtime.

## Test/Build Signals
Shadow mapping startup tests, access-check tests, and report shadow dumps validate the mapping. Build success confirms all users agree on the inline API.
