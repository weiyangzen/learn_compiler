# Research: sources/linux/arch/mips/include/asm/sgi/heart.h

## Purpose
This header describes the SGI IP30 HEART system-controller ASIC. It provides a typed register map, timer constants, interrupt numbering, and a large set of bit definitions for memory, error, and interrupt control.

## Important APIs/Data Structures
The key data structure is `struct ip30_heart_regs`, mapped at `HEART_XKPHYS_BASE`. Important constants include `HEART_MEMORY_BANKS`, `HEART_MAX_CPUS`, `HEART_NS_PER_CYCLE`, `HEART_CYCLES_PER_SEC`, interrupt masks and numbers such as `HEART_L3_INT_TIMER`, and numerous register-field macros like `HM_*`, `HEART_MEMREF_*`, `HEART_MEMCFG_*`, `HEART_STAT_*`, and `HC_*`. The global `heart_regs` plus `heart_read` and `heart_write` support MMIO access.

## Control Flow
The header implies several hardware control flows. Platform code reads memory-bank configuration through `mem_cfg`, manages per-CPU interrupt masks with `imr[]`, acknowledges or clears interrupts through `set_isr` and `clear_isr`, and programs timer behavior via `count` and `compare`. Error-handling paths inspect `cause`, `bus_err_*`, and `mem_err_*` registers using the provided bit masks.

## Dependencies
Dependencies include `linux/types.h` and `linux/time.h`. The register pointer uses `__iomem`, and the raw access macros rely on `____raw_readq` and `____raw_writeq` being available from the surrounding include environment.

## Integration Points
This file is the core hardware contract for IP30 platform support: interrupt controller setup, timer source management, memory-bank discovery, and controller error handling all route through the definitions here.

## Risks
The comments themselves note that not all HEART functions are fully understood. That uncertainty, combined with a dense 64-bit MMIO map and many undocumented fields, makes conservative use important. The mixed 32-bit versus 64-bit access requirement for `mem_cfg` is especially easy to misuse.

## Test/Build Signals
Build signals include successful consumption by IP30 platform code. Runtime signals would be correct interrupt routing, usable timer interrupts, sensible memory-bank discovery, and readable cause/error reporting from the MMIO block.
