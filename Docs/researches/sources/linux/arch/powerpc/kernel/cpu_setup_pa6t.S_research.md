# Research: sources/linux/arch/powerpc/kernel/cpu_setup_pa6t.S

## Purpose
Applies PA6T-specific hypervisor-mode control-register setup during CPU initialization or restore.

## Important APIs/Data Structures
- Assembly entry points/labels: _GLOBAL(__restore_cpu_pa6t), _GLOBAL(__setup_cpu_pa6t)

## Control Flow
Both `__restore_cpu_pa6t` and `__setup_cpu_pa6t` share the same body. The routine first checks whether the processor is running in HV mode and returns immediately otherwise; in HV mode it updates HID5 and LPCR bits before returning.

## Dependencies
- Includes: #include <asm/processor.h>, #include <asm/page.h>, #include <asm/cputable.h>, #include <asm/ppc_asm.h>, #include <asm/asm-offsets.h>, #include <asm/cache.h>

## Integration Points
Selected by the CPU setup machinery for PA Semi PA6T systems and depends on processor/cache register definitions plus generated offsets imported from the standard low-level headers.

## Risks
HV-mode gating means the routine is silent on non-HV boots, so platform assumptions matter. Wrong control bits can destabilize privileged execution with little diagnostic context.

## Test/Build Signals
Build signal comes from `CONFIG_PPC_BOOK3S_64`. Runtime validation requires booting PA6T hardware or an equivalent environment in both setup and restore paths.
