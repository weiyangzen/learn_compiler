# Research: sources/linux/arch/arm/include/asm/hardware/locomo.h

## Purpose
This file contains the definitions for the LoCoMo G/A Chip Interrupt controller

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `locomolcd_power`, `locomo_driver_register`, `locomo_driver_unregister`, `locomo_gpio_set_dir`, `locomo_gpio_read_level`, `locomo_gpio_read_output`, `locomo_gpio_write`, `locomo_m62332_senddata`, and 1 more.
- Important data structures include structs `locomo_dev`, `locomo_driver`, `locomo_platform_data`.
- Notable macros or constants include `_ASM_ARCH_LOCOMO`, `locomo_writel`, `locomo_readl`, `LOCOMO_VER`, `LOCOMO_ST`, `LOCOMO_C32K`, `LOCOMO_ICR`, `LOCOMO_MCSX0`, and 109 more.
- Extern symbols referenced or declared here include `locomolcd_power`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `locomolcd_power`, `locomo_driver_register`, `locomo_driver_unregister`, `locomo_gpio_set_dir`, and 5 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `locomo_dev`, `locomo_driver`, `locomo_platform_data`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `locomolcd_power`, `locomo_driver_register`, `locomo_driver_unregister`, `locomo_gpio_set_dir`, `locomo_gpio_read_level`, `locomo_gpio_read_output`, `locomo_gpio_write`, `locomo_m62332_senddata`, and 1 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `_ASM_ARCH_LOCOMO` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
