# Research: sources/linux/arch/powerpc/platforms/Kconfig

## Purpose
This Kconfig file defines the selectable platform policy for `sources/linux/arch/powerpc/platforms/Kconfig`. It contributes menu structure, platform symbols, and dependency rules that decide whether the related PowerPC support code is even compiled; the visible symbols here include `KVM_GUEST`, `EPAPR_PARAVIRT`, `PPC_HASH_MMU_NATIVE`, `PPC_OF_BOOT_TRAMPOLINE`, `PPC_DT_CPU_FTRS`, `PPC_SMP_MUXED_IPI`, `IPIC`, `MPIC`, ....

## Important APIs/Data Structures
The important structures here are configuration symbols rather than C types: `KVM_GUEST`, `EPAPR_PARAVIRT`, `PPC_HASH_MMU_NATIVE`, `PPC_OF_BOOT_TRAMPOLINE`, `PPC_DT_CPU_FTRS`, `PPC_SMP_MUXED_IPI`, `IPIC`, `MPIC`, `MPIC_TIMER`, `FSL_MPIC_TIMER_WAKEUP`, `PPC_EPAPR_HV_PIC`, `MPIC_WEIRD`, .... They encode feature visibility, dependency edges, and implied architecture capabilities.

## Control Flow
Control flow here is declarative: Kconfig parses the menu and symbol blocks top-to-bottom, then follows `source` inclusions such as `arch/powerpc/platforms/powernv/Kconfig`, `arch/powerpc/platforms/pseries/Kconfig`, `arch/powerpc/platforms/chrp/Kconfig`, `arch/powerpc/platforms/512x/Kconfig`, `arch/powerpc/platforms/52xx/Kconfig`, `arch/powerpc/platforms/powermac/Kconfig`, `arch/powerpc/platforms/pasemi/Kconfig`, `arch/powerpc/platforms/ps3/Kconfig`, ... to merge subordinate platform menus into the final configuration graph.

## Dependencies
Kconfig dependency expressions and `select` clauses are the critical dependency mechanism here, because they can silently pull in common platform infrastructure such as MPIC, I8259, CPM, or paravirtual support.

## Integration Points
This file integrates with the larger architecture configuration tree through `source` directives and symbol references from architecture, driver, and platform menus.

## Risks
Kconfig risk is mis-selection rather than runtime failure: a wrong dependency, `select`, or default can make platform code unreachable, pull in incompatible infrastructure, or hide required symbols from downstream board configurations.

## Test/Build Signals
Build visibility is controlled directly by Kconfig symbols such as `KVM_GUEST`, `EPAPR_PARAVIRT`, `PPC_HASH_MMU_NATIVE`, `PPC_OF_BOOT_TRAMPOLINE`, `PPC_DT_CPU_FTRS`, `PPC_SMP_MUXED_IPI`, `IPIC`, `MPIC`, `MPIC_TIMER`, `FSL_MPIC_TIMER_WAKEUP`, ....
