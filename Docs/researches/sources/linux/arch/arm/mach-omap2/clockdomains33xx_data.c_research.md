# Research: sources/linux/arch/arm/mach-omap2/clockdomains33xx_data.c

## Purpose
Defines AM33xx clockdomain objects and registers them with the AM33xx clockdomain operations.

## Important APIs/data structures
- Static `struct clockdomain` objects for peripheral, wakeup, MPU, RTC, GFX, CPSW, PRUSS, and related AM33xx domains.
- `clockdomains_am33xx[]` registration list.
- `am33xx_clockdomains_init()`.

## Control flow
Initialization directly registers `am33xx_clkdm_operations`, adds the static AM33xx clockdomain table, and calls `clkdm_complete_init()`. There is no CPU guard inside this file; selection is expected to be controlled by build/runtime call sites.

## Dependencies
Depends on AM33xx CM register offsets and the generic clockdomain framework. Several domains use `CLKDM_CAN_SWSUP`, while `l4ls_clkdm` also sets `CLKDM_STANDBY_FORCE_WAKEUP`.

## Integration points
Provides the AM33xx-specific domain topology and PRCM register coordinates consumed by `clockdomain.c` and the AM33xx low-level ops.

## Risks
This file is almost entirely static register metadata, so the main risk is wrong `cm_inst`/`clkdm_offs` pairing. Because most domains are software-supervised only, policy bugs in higher layers can more directly affect power behavior.

## Test/build signals
Successful init requires the AM33xx ops implementation and matching powerdomain names. Runtime validation appears as working domain gating and suspend/resume behavior on AM33xx systems.
