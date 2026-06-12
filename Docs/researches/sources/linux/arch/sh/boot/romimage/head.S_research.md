# Research: sources/linux/arch/sh/boot/romimage/head.S

## Purpose
ROM-image entry assembly for SH boot loaders. It performs minimal startup and dispatches into board-specific image loading code.

## Important APIs/Data Structures
- Assembly entry labels: `romstart`, `empty_zero_page_dst_adj`, `bytes_to_load`, `loader_function`, `loaded_code_offs`, `loaded_code`, `empty_zero_page_dst`, `extra_data_pos`, ....
- Included assembly headers: `<asm/page.h>`, `<mach/romimage.h>`.

## Control Flow
Execution enters through assembly labels such as `romstart`, `empty_zero_page_dst_adj`, `bytes_to_load`, `loader_function`, `loaded_code_offs`, .... The code runs in a strict linear boot or helper sequence, using branches and register conventions instead of the C runtime.

## Dependencies
- Assembly include dependencies: `<asm/page.h>`, `<mach/romimage.h>`.
- The file depends on the SH calling convention, register layout, and linker-provided symbols being exactly correct.

## Integration Points
- Integrates with the ROM-image boot path, where the entry assembly and medium-specific loader cooperate to fetch the kernel payload.

## Risks
- The code runs before normal debugging facilities exist, so register, stack, or relocation mistakes usually fail as hangs rather than recoverable errors.
- These routines depend on exact SH instruction semantics and calling conventions, making them sensitive to CPU-family differences.

## Test/Build Signals
- Successful assembly, linking, and an actual boot handoff are the main signals; failures commonly appear as early hangs before the normal console is active.
