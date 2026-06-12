# Research: sources/linux/arch/powerpc/kernel/cpu_setup_e500.S

## Purpose
Implements cache enablement, interrupt-vector setup, idle-state programming, and variant-specific control-register handling for e500/e500mc/e5500/e6500 Book3E processors.

## Important APIs/Data Structures
- Key macros: PW20_WAIT_IDLE_BIT, AV_WAIT_IDLE_BIT
- Assembly entry points/labels: _GLOBAL(__e500_icache_setup), _GLOBAL(__e500_dcache_setup), _GLOBAL(setup_pw20_idle), _GLOBAL(setup_altivec_idle), _GLOBAL(__setup_cpu_e6500), _GLOBAL(__setup_cpu_e500v1), _GLOBAL(__setup_cpu_e500v2), _GLOBAL(__setup_cpu_e500mc), _GLOBAL(__setup_cpu_e5500), _GLOBAL(__restore_cpu_e6500)

## Control Flow
Common helpers `__e500_icache_setup` and `__e500_dcache_setup` enable and invalidate L1 caches. Variant entry points then layer IVOR initialization, category E.HV detection, perfmon and doorbell setup, idle-state programming, feature-bit masking, and restore-time reinitialization. The file also provides explicit cache flush routines used for shutdown or CPU-down paths on supported cores.

## Dependencies
- Includes: #include <linux/linkage.h>, #include <asm/page.h>, #include <asm/processor.h>, #include <asm/cputable.h>, #include <asm/ppc_asm.h>, #include <asm/nohash/mmu-e500.h>, #include <asm/asm-offsets.h>, #include <asm/mpc85xx.h>
- Notable compile-time symbols: PW20_WAIT_IDLE_BIT, AV_WAIT_IDLE_BIT

## Integration Points
Hooks into CPU-spec setup, uses generated offsets, MMU-e500 definitions, SoC register macros, and external IVOR/perfmon helper routines. Config guards split behavior across 32-bit e500, 64-bit Book3E, and E.HV-capable parts.

## Risks
This code is highly configuration and CPU-model sensitive; a wrong branch can leave exception vectors, cache state, or hypervisor capabilities misprogrammed. Because many routines run before the scheduler and console are stable, failures are usually hard hangs or unexplained early faults.

## Test/Build Signals
Build signals come from `CONFIG_PPC_E500`, `CONFIG_PPC_E500MC`, `CONFIG_PPC_BOOK3E_64`, and related SoC options. Runtime validation includes boot, secondary-CPU bring-up, idle/resume behavior, and CPU hot-unplug or shutdown flush paths.
