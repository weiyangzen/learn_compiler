# Research: sources/linux/arch/powerpc/kernel/cpu_setup_44x.S

## Purpose
Provides early CPU-setup entry points for 44x-family embedded cores, applying FPU/APU enablement and selected errata workarounds per CPU variant.

## Important APIs/Data Structures
- Key macros: DCRN_PLB4A0_ACR
- Assembly entry points/labels: _GLOBAL(__setup_cpu_440ep), _GLOBAL(__setup_cpu_440epx), _GLOBAL(__setup_cpu_440grx), _GLOBAL(__setup_cpu_460ex), _GLOBAL(__setup_cpu_460gt), _GLOBAL(__setup_cpu_460sx), _GLOBAL(__setup_cpu_apm821xx), _GLOBAL(__setup_cpu_440x5), _GLOBAL(__setup_cpu_440gx), _GLOBAL(__setup_cpu_440spe)

## Control Flow
Variant-specific global labels dispatch into small common helpers. `__init_fpu_44x` clears the CCR0 DAPUIB flag to enable the APU/FPU path, and `__plb_disable_wrp` disables PLB write pipelining to avoid the documented DDR SDRAM erratum. Setup labels compose those helpers differently depending on the affected CPU model.

## Dependencies
- Includes: #include <asm/processor.h>, #include <asm/cputable.h>, #include <asm/ppc_asm.h>
- Notable compile-time symbols: DCRN_PLB4A0_ACR

## Integration Points
Called from generic PowerPC CPU-spec setup machinery, and depends on SPR/DCR definitions from processor and cputable headers plus the external `__fixup_440A_mcheck` routine.

## Risks
A wrong variant hookup leaves hardware errata or FPU plumbing unhandled very early in boot. Because the code is tiny and assembly-only, regressions often show up as platform-specific instability rather than obvious compile errors.

## Test/Build Signals
Build signal is inclusion under `CONFIG_44x`. Runtime validation comes from booting the named 440/460/APM821xx variants and confirming machine-check and memory-write stability.
