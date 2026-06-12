# Research: sources/linux/arch/mips/include/asm/setup.h

## Purpose
This header exposes early MIPS platform setup hooks used during exception-vector installation, early console bring-up, trap/TLB initialization, and optional relocatable-kernel flow.

## Important APIs/Data Structures
Important APIs include `prom_putchar`, `setup_early_printk`, `setup_8250_early_printk_port`, `set_handler`, `set_uncached_handler`, `set_vi_handler`, `set_except_vector`, `per_cpu_trap_init`, `cpu_cache_init`, `tlb_init`, and, under relocatable builds, `relocate_kernel` and `plat_post_relocation`. Important globals are `ebase` and `hwrena`. The file also defines `vi_handler_t`.

## Control Flow
Boot code uses these hooks in a staged way: initialize early console output, install handlers or exception vectors at specific offsets, configure per-CPU trap state, initialize caches and TLBs, and optionally relocate the kernel before continuing with platform-specific post-relocation work. `setup_8250_early_printk_port()` becomes a no-op inline when that early console backend is disabled.

## Dependencies
Dependencies include `linux/init.h`, `linux/types.h`, and `uapi/asm/setup.h`. Some declarations are only meaningful if other low-level trap and relocation support is present elsewhere in the MIPS port.

## Integration Points
This header is shared by early boot, exception setup, early printk, and relocatable-kernel support. It provides the common front door for platform code to hook into architecture-managed startup sequencing.

## Risks
The sensitive area is early boot ordering. Handlers, uncached vectors, and relocation logic all operate before the system is fully initialized, so misuse of these APIs can leave the machine without working exceptions or console output.

## Test/Build Signals
Build signals include clean compilation in both relocatable and non-relocatable builds and with or without `CONFIG_EARLY_PRINTK_8250`. Runtime signals would include working early printk, correct exception-vector installation, and successful TLB/cache setup during boot.
