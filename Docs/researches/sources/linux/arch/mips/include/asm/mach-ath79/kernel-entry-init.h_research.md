# Research: sources/linux/arch/mips/include/asm/mach-ath79/kernel-entry-init.h

## Purpose
This header injects ATH79-specific assembly into early kernel entry. Its main job is to normalize the KSEG0 coherency algorithm so the CPU runs with cacheable, noncoherent, write-back, write-allocate behavior even if the bootloader left a slower write-through mode configured.

## Important APIs/Data Structures
The exposed interface is two assembly macros: `kernel_entry_setup` and `smp_slave_setup`. `kernel_entry_setup` rewrites `CP0_CONFIG`; `smp_slave_setup` is intentionally empty here.

## Control Flow
The MIPS entry path expands `kernel_entry_setup` before normal C runtime is available. The macro reads `CP0_CONFIG`, clears the coherency mode bits, sets `CONF_CM_CACHABLE_NONCOHERENT`, writes the register back, and executes a `nop` hazard slot.

## Dependencies
It depends on the assembler environment already defining `CP0_CONFIG`, `CONF_CM_CMASK`, and `CONF_CM_CACHABLE_NONCOHERENT`. It also depends on inclusion from the generic MIPS entry code rather than direct C usage.

## Integration Points
This file integrates with the earliest boot path and complements the CPU feature overrides by ensuring the runtime cache mode matches the assumptions made elsewhere in the port. It is specifically about repairing bootloader state before normal kernel init continues.

## Risks
Any mistake in this file breaks very early boot and is difficult to debug because it runs before standard diagnostics. The empty `smp_slave_setup` also documents that there is no extra per-slave setup here; SMP-capable variants would need separate handling if requirements changed.

## Test/Build Signals
Build success depends on correct assembly inclusion and symbol availability. Runtime signals are improved early-boot performance and absence of cache/coherency anomalies caused by inheriting an unfavorable bootloader KSEG0 mode.
