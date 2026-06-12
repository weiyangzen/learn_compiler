# Research: sources/linux/drivers/soc/bcm/brcmstb/pm/s3-mips.S

## Purpose
Implements the low-level MIPS S3 deep-standby entry and warm reentry path for Broadcom STB BMIPS systems.

## Important APIs/Data Structures
Exports `brcm_pm_do_s3(aon_ctrl_base, dcache_linesz)` and global label `s3_reentry`. It shares `gp_regs` with `pm-mips.c` for saved general-purpose registers and CP0 status.

## Control Flow
On entry, it saves callee registers, stack/global pointers, return address, and CP0 status into `gp_regs`, writes back the cache line containing that storage, programs AON PM control with `PM_WARM_CONFIG`, enables CP0 interrupt 2, and waits. Warm reentry clears branch predictor structures, initializes MMU defaults, calls `plat_wired_tlb_setup`, restores saved registers and CP0 status, then returns zero to the C resume path.

## Dependencies
Depends on BMIPS CP0 registers, `BMIPS_WARM_RESTART_VEC`, `PM_DEFAULT_MASK`, and `plat_wired_tlb_setup`. PM bit definitions come from `pm.h`.

## Integration Points
`pm-mips.c` writes AON SRAM magic and the `s3_reentry` address before calling this routine, then restores CP0/MEMC context after it returns.

## Risks
The routine runs across a deep power transition with caches and MMU state changing. Any mismatch in saved register layout, cache writeback size, or warm vector setup can prevent resume.

## Test/Build Signals
Built for BMIPS generic kernels. The meaningful test signal is a complete suspend-to-RAM and resume cycle that returns to `brcmstb_pm_s3()`.
