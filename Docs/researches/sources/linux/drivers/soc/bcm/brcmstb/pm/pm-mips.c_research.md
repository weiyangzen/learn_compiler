# Research: sources/linux/drivers/soc/bcm/brcmstb/pm/pm-mips.c

## Purpose
Implements MIPS-specific Broadcom STB S2 standby, S3 suspend-to-RAM, and S5 power-off handling. It maps AON, MEMC, and timer registers, prepares hardware state, and delegates final low-power entry to assembly routines.

## Important APIs/Data Structures
`struct brcmstb_pm_control` stores mapped AON, SRAM, timer, and MEMC bases. `struct brcm_pm_s3_context` captures CP0 and MEMC arbitration state. `gp_regs` is shared with S3 assembly. `platform_suspend_ops brcmstb_pm_ops` exposes standby and mem suspend.

## Control Flow
`brcmstb_pm_init()` maps device-tree nodes, registers `pm_power_off`, and calls `suspend_set_ops()`. Standby first performs the AON handshake and redirects interrupt vectors. S2 builds a six-word parameter block and calls `brcm_pm_do_s2()`. S3 writes warm-boot SRAM magic, saves CP0/MEMC context, flushes caches/TLBs, calls `brcm_pm_do_s3()`, then restores CPU/MEMC state.

## Dependencies
Depends on BMIPS CP0 helpers, `bmips_cpu_setup()`, AON/DDR PHY/MEMC/timer DT nodes, and assembly declarations from `pm.h`.

## Integration Points
Hooks into kernel suspend through `suspend_set_ops()` and system poweroff through `pm_power_off`. Assembly files consume the AON base, cache-line sizes, and restart-vector information assembled here.

## Risks
This is sensitive to MMIO ordering, interrupt vector state, cache flushes, and MEMC count. Missing mappings abort init. S3 relies on correct AON SRAM warm-boot contract and CP0 restoration.

## Test/Build Signals
Build requires BMIPS/MIPS support. Runtime signals include successful mapping logs only on error; validation requires S2 standby resume, S3 suspend/resume, and S5 power-off on matching Broadcom STB hardware.
