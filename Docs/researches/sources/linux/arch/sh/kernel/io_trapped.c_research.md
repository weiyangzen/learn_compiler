# Research: sources/linux/arch/sh/kernel/io_trapped.c

## Purpose
Implements trapped I/O emulation for selected address windows. It maintains registration metadata describing regions that should be handled by a software trap path instead of normal direct access.

## Important APIs/Data Structures
- Key functions: `trapped_io_setup()`, `register_trapped_io()`, `list_for_each_entry()`, `lookup_address()`, `copy_word()`, `from_device()`, `to_device()`, `handle_trapped_io()`
- Exported symbols: `trapped_io`, `trapped_mem`

## Control Flow
Startup parsing can disable the feature via the noiotrap boot option. register_trapped_io() records handlers, lookup_address()/copy_word() find and service matching regions, and handle_trapped_io() becomes the central dispatch routine that interprets trapped accesses and forwards them to per-region callbacks.

## Dependencies
- Included headers indicate dependencies on `linux/kernel.h`, `linux/mm.h`, `linux/bitops.h`, `linux/vmalloc.h`, `linux/module.h`, `linux/init.h`, `asm/mmu_context.h`, `linux/uaccess.h`, `asm/io.h`, `asm/io_trapped.h`.
- Legacy setup parsing is exposed through `noiotrap` -> `trapped_io_setup`.

## Integration Points
Exports trapped_io and trapped_mem state for other architecture code, integrates with asm/io_trapped.h consumers, and uses vmalloc plus spinlocks to maintain the registry safely.

## Risks
This is effectively an emulation layer in the fault path. Wrong region matching or copy semantics can turn ordinary MMIO accesses into recursive traps or silent data corruption. Concurrency around the trapped region registry also matters because faults can happen on any CPU.

## Test/Build Signals
- Build signals include the boot-parameter parser and GPL exports. Runtime signals are successful registration of trapped regions, correct emulated reads/writes, and clean opt-out behavior with the noiotrap command-line switch.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
