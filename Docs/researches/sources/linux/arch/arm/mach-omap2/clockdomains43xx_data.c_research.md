# Research: sources/linux/arch/arm/mach-omap2/clockdomains43xx_data.c

## Purpose
Declares AM43xx clockdomains with their PRCM partition, instance, offset, and capability flags, then registers them with the AM43xx clockdomain framework.

## Important APIs/data structures
- Static `struct clockdomain` objects covering MPU, peripheral interconnect, RTC, tamper, DSS, EMIF, graphics, wakeup, and other AM43xx domains.
- `clockdomains_am43xx[]` registration list.
- `am43xx_clockdomains_init()`.

## Control flow
Initialization registers `am43xx_clkdm_operations`, the AM43xx clockdomain table, and then finalizes generic framework initialization.

## Dependencies
Depends on `clockdomain.h`, `prcm44xx.h`, and `prcm43xx.h` for partition/instance constants. It assumes matching powerdomains already exist.

## Integration points
Supplies AM43xx static domain metadata to the generic clockdomain core. Because AM43xx can lose clockdomain context during RTC-DDR suspend, the core's AM43xx-specific notifier path in `clockdomain.c` is especially relevant to these definitions.

## Risks
The file is straightforward static metadata, but omissions in flags can change whether a domain is hardware- or software-supervised. Some domains intentionally have no explicit flags, relying on default framework handling, which can be subtle.

## Test/build signals
Build success depends on symbol consistency with PRCM headers and the AM43xx ops implementation. Runtime confidence comes from stable suspend/resume and domain enable/disable behavior on AM43xx hardware.
