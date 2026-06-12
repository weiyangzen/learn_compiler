# Research: sources/linux/arch/powerpc/kernel/setup_32.c

## Purpose
This file provides the 32-bit PowerPC-specific half of architecture setup. It handles very early machine initialization, optional cache-control command-line tuning, platform init dispatch, interrupt-stack allocation, idle/power-save hookup, and default cache metadata setup.

## Important APIs/Data Structures
- `machine_init(u64 dt_ptr)`: earliest 32-bit C entry before `start_kernel()`.
- `ppc_setup_l2cr()` and `ppc_setup_l3cr()`: command-line handlers for manual cache-control register programming.
- `ppc_init()`: architecture initcall that clears the progress line and runs the platform `ppc_md.init` hook.
- Stack/setup helpers `irqstack_early_init()`, `emergency_stack_init()`, `exc_lvl_early_init()`, `setup_power_save()`, and `initialize_cache_info()`.

## Control Flow
- `machine_init()` enables feature keys, early ioremap, and early debug output, patches a memcpy/memset site, parses the flattened device tree, initializes the MMU, and sets up the kdump trampoline.
- Later, `ppc_init()` performs platform-specific initialization through the machine descriptor after the common architecture state exists.
- Early stack helpers allocate per-CPU interrupt/emergency stacks from memblock.
- `setup_power_save()` chooses the idle callback based on CPU family and feature bits.

## Dependencies
- Early patching and feature-key infrastructure.
- FDT parsing, early MMU setup, kdump, memblock, and machine descriptor callbacks.
- Architecture cache-control helpers such as `_set_L2CR()` and `_set_L3CR()`.

## Integration Points
- `setup-common.c` relies on this file to provide the 32-bit implementations declared in `setup.h`.
- Boot assembly reaches `machine_init()` before generic kernel initialization.
- Command-line parsing exposes the `l2cr=` and `l3cr=` knobs.

## Risks
- This code runs extremely early, before most kernel services are safe, so ordering mistakes are expensive.
- Manual cache-register overrides can force hardware into unsupported settings.
- Stack allocation assumptions depend on lowmem behavior on 32-bit kernels.

## Test/Build Signals
- `__setup("l2cr=", ...)` and `__setup("l3cr=", ...)` register boot parameters.
- `arch_initcall(ppc_init)` connects late 32-bit platform init.
- Several helpers compile only under `CONFIG_BOOKE` or `CONFIG_VMAP_STACK`.
