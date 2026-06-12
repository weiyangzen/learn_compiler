# Research: sources/linux/drivers/pmdomain/rockchip/Kconfig

## Purpose
This file defines the Rockchip generic PM-domain configuration symbol.

## Important APIs/Data Structures
This Kconfig fragment defines build-time symbols rather than C APIs. The important symbols are: ROCKCHIP_PM_DOMAINS. These symbols gate which platform power-domain providers are compiled and whether generic PM domain support is selected or required.

## Control Flow
Kconfig evaluation enters this file from the parent PM-domain Kconfig. User-visible prompts are normally restricted by architecture predicates or `COMPILE_TEST`; selected helper symbols pull in the matching family driver. No runtime control flow exists in this file.

## Dependencies
Dependencies are expressed through `depends on`, `default`, and `select` clauses: `ARCH_ROCKCHIP || COMPILE_TEST`, `PM`, `HAVE_ARM_SMCCC_DISCOVERY`, and `REGULATOR`; it selects `PM_GENERIC_DOMAINS` and defaults to `ARCH_ROCKCHIP`.. The fragment relies on the kernel Kconfig system and on architecture symbols from the surrounding tree.

## Integration Points
The symbols here are consumed by the sibling Makefile and by `#ifdef CONFIG_*` match tables in the corresponding drivers. Device-tree compatible strings only become useful when the relevant symbol compiles its driver object.

## Risks
The main risk is stale symbol wiring: adding a source file, compatible, or SoC table without updating this Kconfig prevents the driver from being built outside implicit architecture defaults. Over-broad defaults can also compile platform code on unintended configurations.

## Test/Build Signals
Useful signals are `make olddefconfig`, `make ARCH=<target> menuconfig`, and compile-test builds with `COMPILE_TEST=y`. Confirm that enabling each symbol produces the expected object from the sibling Makefile and that no unmet dependency warnings are emitted.
