# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_regs.h

## Purpose
Collects machine-specific constants, address-space definitions, register offsets, or override macros used by architecture code and low-level drivers. The header primarily serves as a compile-time map of platform conventions.

## Important APIs/Data Structures
Representative macros/constants: `BCM63XX_REGS_H_`, `PERF_REV_REG`, `REV_CHIPID_SHIFT`, `REV_CHIPID_MASK`, `REV_REVID_SHIFT`, `REV_REVID_MASK`, `PERF_CKCTL_REG`, `CKCTL_3368_MAC_EN`, `CKCTL_3368_TC_EN`, `CKCTL_3368_US_TOP_EN`, `CKCTL_3368_DS_TOP_EN`, `CKCTL_3368_APM_EN`.

## Control Flow
There is usually no direct runtime control flow in the header. Instead, callers use the constants to branch, size regions, compute addresses, or select register bits while executing machine initialization and device-driver paths.

## Dependencies
Depends on surrounding MIPS architecture headers and, when included, generic helper headers that supply the underlying mechanisms these constants parameterize.

## Integration Points
Integration points are low-level architecture setup, memory and I/O mapping code, and drivers that need exact platform constants rather than generic defaults.

## Risks
The main risk is semantic drift between symbolic constants and the actual hardware or firmware contract. Since these definitions are reused widely, a single incorrect value can create broad initialization or I/O failures.

## Test/Build Signals
Build signal is broad compile coverage wherever the macros are consumed. Runtime signals vary by header type but typically show up as successful mapping, register access, address translation, or platform bring-up.
