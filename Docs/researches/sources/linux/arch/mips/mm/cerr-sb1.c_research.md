# Research: sources/linux/arch/mips/mm/cerr-sb1.c

## Purpose
This file decodes and handles SiByte SB1 cache-error exceptions once the low-level vector code has transferred control into C.

## Important APIs/Data Structures
Important routines are `sb1_cache_error()`, the error-register pretty-printers `breakout_errctl()`, `breakout_cerri()`, and `breakout_cerrd()`, the optional `check_bus_watcher()` support, and the parity/data extraction helpers used to inspect I-cache and D-cache state after a fault.

## Control Flow
When entered from the cache-error vector the handler snapshots CP0 error registers, prints a structured decode of the error type, conditionally inspects I-cache and D-cache tags/data to confirm the reported problem, queries the external bus watcher if configured, and finally either stalls forever or panics so the corrupted machine state is preserved for debugging.

## Dependencies
It depends on SB1250 register definitions, CP0 cache-error register layouts, optional bus-watcher support, and the assembly vector that invokes it. Visible compile-time dependencies include `<linux/sched.h>`, `<asm/mipsregs.h>`, `<asm/sibyte/sb1250.h>`, `<asm/sibyte/sb1250_regs.h>`, `<asm/io.h>`, `<asm/sibyte/sb1250_scd.h>`.

## Integration Points
This file is paired with `cex-sb1.S`, which gets execution into a safe enough context to call `sb1_cache_error()`. It also ties into SiByte bus-watcher support and board configuration options that choose between panic and stall behavior.

## Risks
Cache-error handling runs in a fundamentally compromised state, so every extra memory access is risky. The file already carries erratum-driven restrictions such as avoiding `L2_ECC_TAG`, and it must balance diagnostic depth against making the failure less reproducible or less inspectable.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_CPU_SB1` and related SiByte options plus clean linkage from the SB1 exception vector. Runtime signals are mostly crash-path diagnostics: the expected printed decode when a cache error is forced or observed on SB1 hardware.
