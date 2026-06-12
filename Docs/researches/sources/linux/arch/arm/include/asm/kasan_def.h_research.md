# Research: sources/linux/arch/arm/include/asm/kasan_def.h

## Purpose
Space to use as shadow memory for KASan as follows: |    | |-> Static kernel image (vmlinux) BSS and page table

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_KASAN_DEF_H`, `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_END`, `KASAN_SHADOW_START`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_KASAN`, `CONFIG_KASAN_SHADOW_OFFSET`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_KASAN`, `CONFIG_KASAN_SHADOW_OFFSET`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_KASAN_DEF_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
