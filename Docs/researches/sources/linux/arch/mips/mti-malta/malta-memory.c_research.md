# Research: sources/linux/arch/mips/mti-malta/malta-memory.c

## Purpose
Supplies Malta-specific memory-init glue. It tracks detected physical memory size, installs an EVA-specific free-init-pages helper, and reports a default CDMM physical base.

## Important APIs/data structures
- Global `physical_memsize` stores firmware-detected RAM size.
- `free_init_pages_eva_malta()` frees init pages using `__pa_symbol()` for EVA mappings.
- `fw_meminit()` conditionally installs `free_init_pages_eva`.
- `mips_cdmm_phys_base()` returns `0x1fc10000`.

## Control flow
`fw_meminit()` checks whether `CONFIG_EVA` is enabled and assigns the EVA-specific callback accordingly. Other code in the Malta platform reads or updates `physical_memsize`, notably the DT shim.

## Dependencies
Depends on memblock/init infrastructure, Malta firmware glue, `asm/cdmm.h`, `asm/maar.h`, and symbol-address conversion helpers.

## Integration points
`prom_init()` in `malta-init.c` calls `fw_meminit()`. `malta-dtshim.c` consumes and updates `physical_memsize`, so this file provides shared state for the board’s memory-discovery path.

## Risks
The logic is small but sits in early memory setup. If EVA-specific free-page translation were wrong, init-memory release would corrupt physical memory accounting.

## Test/build signals
The main signals are the global `physical_memsize` symbol and the conditional assignment of `free_init_pages_eva`. Coverage comes from Malta boot with and without EVA.
