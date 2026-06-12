# Research: sources/linux/arch/hexagon/kernel/hexagon_ksyms.c

## Purpose
This file exports Hexagon-specific symbols that are implemented in assembly, low-level runtime helpers, or libgcc-style support objects so that loadable modules can use them. It is a module-linkage adapter rather than a logic-heavy component.

## Important APIs/Data Structures
The file exports user-access helpers `__clear_user_hexagon`, `raw_copy_from_user`, and `raw_copy_to_user`; VM helpers `__vmgetie`, `__vmsetie`, and `__vmyield`; common routines `memcpy` and `memset`; state variables `__phys_offset` and `_dflt_cache_att`; arithmetic helpers `__hexagon_divsi3`, `__hexagon_modsi3`, `__hexagon_udivsi3`, and `__hexagon_umodsi3`; and networking checksum support via `csum_tcpudp_magic`. The local `DECLARE_EXPORT(name)` macro reduces repetitive `extern` plus `EXPORT_SYMBOL` boilerplate.

## Control Flow
There is no runtime control flow beyond module symbol export registration. The file’s only job is to make otherwise internal low-level routines visible to the module loader and linker.

## Dependencies
It depends on headers for DMA mapping, VM definitions, I/O, and uaccess declarations so that the exported symbols are visible with correct types. It also depends on the corresponding implementations existing in the Hexagon MM, lib, and VM assembly sources.

## Integration Points
`kernel/Makefile` includes this file only when `CONFIG_MODULES` is enabled, so it is active specifically for the module build/link path. It ties together assembly from `vm_ops.S`, memory helpers from `mm/uaccess.c`, and arithmetic helpers from `lib/*.S`.

## Risks
Exporting the wrong symbol set can break external modules at load time or expose unstable internals as de facto module ABI. Because several exports are raw low-level primitives, misuse by modules can also widen the blast radius of bugs.

## Test/Build Signals
The direct signal is successful module linking when `CONFIG_MODULES=y`. Missing or mismatched exports surface as unresolved symbols during module build or insertion.
