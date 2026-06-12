# Research: sources/linux/arch/arm/mach-pxa/smemc.c

## Purpose
Implements PXA3xx static memory controller save/restore support so suspend and resume preserve SMEMC timing and chip-select state.

## Important APIs/Data Structures
- `pxa3xx_smemc_suspend()` snapshots controller registers into static arrays.
- `pxa3xx_smemc_resume()` writes the saved values back.
- `smemc_init()` registers the `syscore_ops` hook for PXA3xx systems.
- `pxa3xx_smemc_get_memclkdiv()` exposes the memory-clock divider derived from `MEMCLKCFG`.

## Control Flow
At init time the file checks `cpu_is_pxa3xx()` and registers syscore callbacks only for that CPU family. During suspend the callback reads `MSC*`, `SXCNFG`, `MEMCLKCFG`, and chip-select address registers into static storage. During resume the values are restored in register order before normal drivers continue.

## Dependencies
Uses raw MMIO access, syscore registration, PXA CPU-family detection, and register offsets from `smemc.h`. The public divider helper is shared through `linux/soc/pxa/smemc.h`.

## Integration Points
This code integrates below device drivers, at the syscore layer, so it runs even when ordinary platform drivers are already suspended. Any PXA low-level suspend code that depends on stable external-memory timing benefits from this restore path.

## Risks
Only a subset of SMEMC state is saved here, so hardware assumptions are baked into the chosen register list. Incorrect ordering or missing registers would cause resume failures that surface far away from this file.

## Test/Build Signals
Registered with `arch_initcall(smemc_init)`. Build-time signals are successful linkage into PXA ARM builds; runtime signals are stable PXA3xx suspend/resume and sensible values from `pxa3xx_smemc_get_memclkdiv()`.
