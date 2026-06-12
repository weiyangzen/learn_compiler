# Research: sources/linux/arch/arm/mach-highbank/sysregs.h

## Purpose
- This header centralizes Calxeda Highbank declarations, constants, or register definitions needed by the machine sources in `mach-highbank`.
- Its job is to keep low-level prototypes and bitfield knowledge consistent across the C and assembly files that share the platform implementation.

## Important APIs/Data Structures
- Notable declarations include `highbank_set_core_pwr`, `highbank_clear_core_pwr`, `highbank_set_pwr_suspend`, `highbank_set_pwr_shutdown`, `highbank_set_pwr_soft_reset`, `highbank_set_pwr_hard_reset`.
- Important compile-time data includes `_MACH_HIGHBANK__SYSREGS_H_`, `HB_SREG_A9_PWR_REQ`, `HB_SREG_A9_BOOT_STAT`, `HB_SREG_A9_BOOT_DATA`, `HB_PWR_SUSPEND`, `HB_PWR_SOFT_RESET`, `HB_PWR_HARD_RESET`, `HB_PWR_SHUTDOWN`.

## Control Flow
- The header itself has no runtime control flow; it shapes control flow indirectly by defining which helpers other machine files can call and which register macros they use.
- Preprocessor guards and conditional declarations decide which pieces are visible for a given configuration such as PM, SMP, or CPU idle.

## Dependencies
- It depends on the Linux and ARM headers it includes, notably <linux/io.h>, <linux/smp.h>, <asm/smp_plat.h>, <asm/smp_scu.h>, "core.h".
- Downstream dependencies are the sibling machine files that include this header to share low-level contracts.

## Integration Points
- Integration is source-level: translation units in this directory include the header to agree on helper names, register offsets, and machine-specific ABI details.
- Where it exposes `extern` declarations, it also forms part of the internal linkage contract for the directory.

## Risks
- These declarations and register definitions are tightly coupled to other low-level files, so stale prototypes or wrong bit definitions can break boot code without local compiler errors.
- Headers in machine code often encode ABI or register-layout assumptions; changing them requires coordinated updates in every C and assembly user.

## Test/Build Signals
- Successful consumers compiling against these declarations or register macros is the main build signal for this header.
- Because headers do not execute, regressions usually surface as compile-time type mismatches, missing symbols, or offset misuse in low-level code.
