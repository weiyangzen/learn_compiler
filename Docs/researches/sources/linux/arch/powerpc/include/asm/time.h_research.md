# Research: sources/linux/arch/powerpc/include/asm/time.h

## Purpose
Architecture timebase, decrementer, and calibration helpers used by the PowerPC timer and clocksource code. The header comment frames it as Common time prototypes and such for all ppc machines Written by Cort Dougan (cort@cs.nmt.edu) to merge Paul Mackerras' version and mine for PReP and Pmac.

## Important APIs/Data Structures
Key callable entry points include `generic_calibrate_decr`, `get_boot_tb`, `get_vtb`, `mfspr`, `get_dec`, `set_dec`, `mtspr`, `tb_ticks_since`. Important data structures or enums include `div_result`. Important compile-time constants/macros include `__POWERPC_TIME_H`, `DEFAULT_PROC_FREQ`, `DEFAULT_TB_FREQ`, `mulhwu`, `mulhdu`. Its direct include surface ties it to `linux/types.h`, `linux/percpu.h`, `asm/processor.h`, `asm/cpu_has_feature.h`, `asm/vdso/timebase.h`.

## Control Flow
Timer and clock code use these declarations in a read-convert-program loop: sample the timebase or decrementer, convert cycles to other units, schedule the next interrupt or calibration step, and publish stable values to tracing or VDSO consumers.

## Dependencies
Direct include dependencies are `linux/types.h`, `linux/percpu.h`, `asm/processor.h`, `asm/cpu_has_feature.h`, `asm/vdso/timebase.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_SPLPAR`, `CONFIG_BOOKE`, `CONFIG_PPC64`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`.

## Integration Points
These definitions integrate with clocksource/clockevent code, calibration, decrementer interrupt programming, tracing, and the VDSO time fast path.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_SPLPAR`, `CONFIG_BOOKE`, `CONFIG_PPC64`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`. Signals include stable timebase reads, correct decrementer programming, and coherent values reaching tracing or VDSO consumers. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `generic_calibrate_decr`, `get_boot_tb`, `get_vtb`, `mfspr`.
