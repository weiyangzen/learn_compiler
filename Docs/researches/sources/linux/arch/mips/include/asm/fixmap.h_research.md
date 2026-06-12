# Research: sources/linux/arch/mips/include/asm/fixmap.h

## Purpose
fixmap.h: compile-time virtual memory allocation. Support of BIGMEM added by Gerhard Wichert, Siemens AG, July 1999. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Notable enums include `enum fixed_addresses`. Exported entry points include `fixrange_init()`. The macro surface is anchored by `FIX_N_COLOURS`, `FIXADDR_SIZE`, `FIXADDR_START`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `fixrange_init()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `asm/page.h`, `spaces.h`, `linux/threads.h`, `asm/kmap_size.h`, `asm-generic/fixmap.h`. Compile-time variation is controlled by `CONFIG_HIGHMEM`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 79 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
