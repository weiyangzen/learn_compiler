# Research: sources/linux/arch/arm/mach-omap2/soc.h

## Purpose
This header is the SoC identification hub for the OMAP/AM/TI81xx/DRA family support code. It exposes revision/type queries, inline family/subclass predicates, and feature-bit helpers used throughout the mach-omap2 subsystem.

## Important APIs/data structures
- Core queries: `omap_type()`, `omap_rev()`, and `soc_is_omap()`.
- Macro-generated predicates such as `is_omap44xx()`, `is_am335x()`, `is_am43xx()`, `is_dra7xx()`, and many subclass/package tests.
- Legacy exact-type predicates like `cpu_is_omap3430()`.
- Feature bit storage `omap_features` and helper predicates such as `omap3_has_l2cache()`, `omap3_has_io_wakeup()`, `omap3_has_io_chain_ctrl()`, and `omap4_has_perf_silicon()`.

## Control flow
The header is declarative, but its inline predicates shape runtime branching across the PM and PRM code. For example, OMAP3 PRM initialization checks `omap3_has_io_wakeup()` and `omap3_has_io_chain_ctrl()`, OMAP2 SDRC code checks `cpu_is_omap2420()` / `cpu_is_omap2422()`, and OMAP4-style PRM initialization tests `soc_is_am43xx()` to install a context-save notifier.

## Dependencies
- Includes SoC-specific register/revision headers (`omap24xx.h`, `omap34xx.h`, `omap44xx.h`, `ti81xx.h`, `am33xx.h`, `omap54xx.h`) plus `<linux/bitops.h>` and `<linux/of.h>`.

## Integration points
- `prm3xxx.c`, `prm44xx.c`, and `sdrc2xxx.c` all branch on predicates defined here.
- Broader mach-omap2 code uses the same predicates to bind clocks, power domains, and low-level PM features to the detected silicon.

## Risks
- The header mixes modern family predicates, feature bits, and legacy `cpu_is_*` helpers, which can lead to inconsistent detection style.
- Wrong revision encoding in `omap_rev()` would cascade into many unrelated subsystems.

## Test/build signals
- Very strong compile-time signal because this header is foundational across mach-omap2.
- Runtime signal is correct family/revision detection, which is a prerequisite for nearly every PM, SDRC, and PRM path in this subset.
