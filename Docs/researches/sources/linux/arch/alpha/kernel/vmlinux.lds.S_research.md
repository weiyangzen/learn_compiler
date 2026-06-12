# Research: sources/linux/arch/alpha/kernel/vmlinux.lds.S

## Purpose
Defines the Alpha kernel linker script. It selects the image base address, output format, program headers, and ordering of text, init, percpu, data, BSS, debug, and discard sections.

## Important APIs/Data Structures
- Linker-script directives: `OUTPUT_FORMAT("elf64-alpha")`, `OUTPUT_ARCH(alpha)`, `ENTRY(__start)`, `PHDRS`.
- Section layout markers: `_text`, `_etext`, `__init_begin`, `__init_end`, `_sdata`, `_edata`, `_end`, `swapper_pg_dir`, `jiffies`.
- Section macros from `asm-generic/vmlinux.lds.h`: `RO_DATA`, `INIT_TEXT_SECTION`, `INIT_DATA_SECTION`, `PERCPU_SECTION`, `RW_DATA`, `BSS_SECTION`, `DISCARDS`.

## Control Flow
At link time, the script chooses one of two Alpha legacy start addresses, emits text first, follows with RO data, init/percpu sections, RW data, GOT/sdata, BSS, debug notes, and discard regions. The init range is aligned to `THREAD_SIZE` so extra padding can be freed after init. Program headers expose loadable text and note segments for the final kernel image.

## Dependencies
- `asm-generic/vmlinux.lds.h` and Alpha headers for cache/page/thread/setup constants.
- Kbuild and the linker, which interpret the macros and symbols.

## Integration Points
- Every Alpha kernel link uses this script.
- Boot code depends on the selected entry point and symbol layout.
- Memory-management and init-freeing code rely on markers such as `__init_begin`/`__init_end`.

## Risks
- Linker scripts are globally sensitive; a wrong alignment or section order can break boot, percpu access, or init-memory freeing.
- The alternate legacy start address means configuration changes can alter low-level boot assumptions.
- The explicit `jiffies = jiffies_64;` alias must stay consistent with generic timekeeping expectations.

## Test/Build Signals
- Build success is a linkable `vmlinux` with resolved section symbols.
- Runtime signals include booting correctly, freeing init memory safely, and sane percpu/data placement.
