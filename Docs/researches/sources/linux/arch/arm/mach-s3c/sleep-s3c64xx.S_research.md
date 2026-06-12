# Research: sources/linux/arch/arm/mach-s3c/sleep-s3c64xx.S

## Purpose
Low-level assembly implementation for linux/arch/arm/plat-s3c64xx/sleep.S Copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk>, used before full kernel services are restored.

## Important APIs/Data Structures
- assembly entry points: s3c_cpu_resume
- macros/constants: S3C64XX_VA_GPIO, LL_UART

## Control Flow
Execution begins at s3c_cpu_resume, which is entered by the bootloader or suspend core with MMU state constrained; the routine performs only minimal register-level work and then branches into the shared ARM resume path.

## Dependencies
- include dependencies: <linux/linkage.h>, <asm/assembler.h>, "map.h", "regs-gpio.h"

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- Resume assembly runs before normal kernel services are available, so even small calling-convention or symbol mistakes can leave the system unable to return from low-power state.

## Test/Build Signals
- The build signal is that the assembler accepts the file and the linked image exports the expected resume symbol.
- Runtime validation is suspend-to-RAM resuming cleanly on hardware; failures usually manifest as hangs before the normal console returns.
