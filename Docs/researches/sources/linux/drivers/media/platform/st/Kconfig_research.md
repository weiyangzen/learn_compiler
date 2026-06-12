# Research: sources/linux/drivers/media/platform/st/Kconfig

## Purpose
`drivers/media/platform/st/Kconfig` is the top-level Kconfig entry point for STMicroelectronics media platform drivers. It groups ST media driver configuration and includes the STI and STM32 submenus.

## Important APIs/Data Structures
- The file emits the menu comment `STMicroelectronics media platform drivers`.
- It sources `drivers/media/platform/st/sti/Kconfig`.
- It sources `drivers/media/platform/st/stm32/Kconfig`.

## Control Flow
Kconfig processing displays the comment and then recursively loads the STI and STM32 platform-driver Kconfig files. There is no runtime code.

## Dependencies
This file depends on the referenced Kconfig paths existing and being reachable from the kernel media platform Kconfig hierarchy.

## Integration Points
The broader media platform Kconfig includes this file to expose ST drivers. The included STI path eventually exposes BDISP, Delta, and HVA options; the STM32 path exposes STM32 media drivers.

## Risks
Incorrect source paths would hide entire ST driver families from configuration. Because this top-level file defines no symbols itself, dependency logic must be handled correctly in the included subdirectories.

## Test/Build Signals
Configuration tests should confirm that `menuconfig` or `oldconfig` reaches both STI and STM32 driver options. Build signals are indirect through selecting and building drivers exposed by the sourced files.
