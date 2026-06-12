# Research: sources/linux/arch/arm/mach-omap2/sleep44xx.S

## Purpose
This assembly file implements OMAP4 SRAM suspend and resume support, including cluster suspend finishing, CPU resume, cache and SCU handling, secure monitor coordination, and a lightweight WFI helper.

## Important APIs/data structures
- Entry points: `omap4_finish_suspend`, `omap4_cpu_resume`, and `omap_do_wfi`.
- Embedded parameter labels include `ppa_zero_params`, `ppa_por_params`, and offsets used for secure monitor calls and L2/SCU restore.
- Uses SMP/SCU, page, and L2 cache support headers.

## Control flow
`omap4_finish_suspend` performs final cache clean/invalidate and SCU bookkeeping, coordinates with secure world, executes WFI, and restores enough state on abort/return. `omap4_cpu_resume` rebuilds CPU, L2, and SMP state on resume, including secure-monitor retries for auxiliary control programming. `omap_do_wfi` is a smaller helper that drains write buffers, coordinates with secure monitor parameters, and executes WFI.

## Dependencies
- Includes linkage, assembler, SCU, page, L2, `omap-secure.h`, `common.h`, `omap44xx.h`, and `omap4-sar-layout.h`.
- Guarded by OMAP4/SMP/PM configuration context in the assembly.

## Integration points
- OMAP4 PRM backend and PM code must prepare SAR/secure parameters expected by this file.
- Resume integrates with shared CPU resume code after low-level state has been restored here.

## Risks
- Secure monitor coordination and SMP/SCU state handling are fragile and highly platform-specific.
- Resume bugs may only manifest on secondary CPUs or only under full off-mode paths.

## Test/build signals
- Build signal is successful assembly and export of suspend/resume symbols.
- Runtime signal is reliable OMAP4 suspend/resume, including cache, SCU, and secure-world interactions.
