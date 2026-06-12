# Research: sources/linux/arch/mips/kernel/vmlinux.lds.S

## Purpose
Defines the MIPS kernel linker script. It selects program headers, sets the entry point, arranges text/data/init/bss/debug sections, handles appended DTB and relocation-table space, and preserves MIPS-specific ABI/debug sections.

## Important APIs/Data Structures
- `OUTPUT_ARCH(mips)` and `ENTRY(kernel_entry)` define the binary architecture and entry symbol.
- `PHDRS` declares the loadable text segment and optional PT_NOTE segment.
- Section layout uses generic linker-script macros plus MIPS-specific additions such as `__dbe_table`, `.mips.machines.init`, `.mdebug*`, `.gptab.*`, and the `.bss..swapper_pg_dir` placement rule.
- Symbol definitions include `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin`, `__init_end`, `_end`, and optional relocation markers.

## Control Flow
- The linker places read-only sections first, then writable data, init sections, percpu, relocation space, optional appended DTB regions, and finally aligned BSS/debug/discard sections.
- Conditional blocks specialize layout for 32-bit vs 64-bit, Octeon note emission, boot-ELF64, relocatable kernels, and appended DTB support.
- BSS is forced to 64K alignment so the swapper page directory lands at a suitable boundary.

## Dependencies
- Depends on generated asm offsets, thread-info constants, and `asm-generic/vmlinux.lds.h` macro definitions.
- Consumed by the linker rather than by runtime C code.

## Integration Points
- Shapes the memory layout expected by trap vectors, init/freeing code, exception tables, percpu placement, relocation tools, and boot loaders.
- The `__dbe_table` section is searched by bus-error handling in `traps.c`.

## Risks
- Seemingly small layout changes can break boot, exception vectors, BSS alignment, relocation tooling, or debug metadata consumers.
- Multiple feature-conditional regions mean regressions may only appear on uncommon build configurations.
- The script intentionally keeps some exit text/data at runtime instead of discarding them at link time due to rodata references.

## Test/Build Signals
- This file is a build artifact definition rather than runtime code.
- Successful kernel link and expected symbols/sections are the primary signals.
- Conditional symbols and sections here are prerequisites for many low-level runtime paths but are not self-tested locally.
