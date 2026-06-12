# Research: sources/linux/arch/m68k/68000/dragen2.c

## Purpose
This file performs board-specific early hardware setup for the Dragon Engine II m68k platform. It installs the machine reset hook, configures chip-select behavior, drives GPIO lines used by the CS8900 Ethernet controller, enables the Ethernet interrupt source, and optionally initializes the LCD controller and backlight.

## Important APIs/Data Structures
`dragen2_reset()` is the board reset implementation. It disables local interrupts, optionally powers down LCD-related outputs, issues a `reset` instruction, reloads the stack pointer and entry address from physical address `0x04000000`, and jumps there.
`init_dragen2(char *command, int size)` is the exported board initialization entry point marked `__init`. The parameters are present for the platform init contract, but this implementation does not use them.
`mach_reset` from `<asm/machdep.h>` is assigned to `dragen2_reset`, integrating this board with the generic machine reset path.
Numerous SoC register macros from `<asm/MC68VZ328.h>` and `"m68328.h"` provide the memory-mapped control surface: `SCR`, `CSGBB`, `CSB`, `PKSEL`, `PKDIR`, `PKDATA`, `PFSEL`, `PFDIR`, `PFDATA`, `PDPOL`, `PDIQEG`, `PDIRQEN`, and the LCD register set such as `LSSA`, `LVPW`, `LXMAX`, `LYMAX`, `LPICF`, `LCKCON`, and `PWMR`.
`screen_bits` from `"screen.h"` supplies the framebuffer base image used when LCD initialization is compiled in.

## Control Flow
Initialization begins in `init_dragen2()` by installing `dragen2_reset` as the machine reset callback.
If `CONFIG_DIRECT_IO_ACCESS` is enabled, the code writes `SCR = 0x10` to permit user access to internal registers.
It then programs chip-select registers with fixed constants for board memory/peripheral layout.
Next it configures CS8900 support GPIO: `PK3` is driven high to release the Ethernet controller from hardware sleep, then `PF5` is toggled low-high-low to generate a hardware reset pulse. The pulse timing is provided by a simple busy-wait loop of 32000 iterations.
After reset, it enables the Ethernet interrupt on `INT1` by programming polarity, edge/level behavior, and the IRQ enable bit in the port D interrupt registers.
If `CONFIG_INIT_LCD` is enabled, the function programs LCD timing and geometry registers, points `LSSA` at `screen_bits`, enables the LCD controller output pin, enables the CCFL backlight circuit, and finally sets PWM-based contrast.
`dragen2_reset()` follows a stricter shutdown path: interrupts are disabled first, optional LCD outputs are turned off, then inline assembly performs the hard reset and transfer of control to the reset vector found at `0x04000000`.

## Dependencies
`<linux/init.h>` provides the `__init` annotation.
`<asm/machdep.h>` provides the machine-dependent hook `mach_reset`.
`<asm/MC68VZ328.h>` and `"m68328.h"` define the MC68VZ328 register and bit macros used for GPIO, interrupt, chip-select, PWM, and LCD control.
`"screen.h"` is only operationally required when `CONFIG_INIT_LCD` is enabled because `screen_bits` is used as the LCD start address.
Behavior is gated by the kernel configuration symbols `CONFIG_DIRECT_IO_ACCESS` and `CONFIG_INIT_LCD`.

## Integration Points
This file plugs into the m68k machine setup path through `init_dragen2()`, which is expected to be called by platform selection code for Dragon Engine II hardware.
The assigned `mach_reset` callback makes the board-specific reset logic reachable from generic kernel reboot paths.
The CS8900 GPIO and interrupt setup support whatever network driver later probes the Ethernet device; this file does not register the driver, but it prepares the hardware so probing can succeed.
The optional LCD path integrates with display code that understands `screen_bits` and the programmed MC68VZ328 LCD controller state.

## Risks
The busy-wait reset delay for the CS8900 is uncalibrated and CPU-speed dependent; timing assumptions may break on variants or future clock configurations.
All register values are magic constants tied to board wiring, so porting or maintenance requires external hardware knowledge not encoded in the source.
`init_dragen2()` ignores its `command` and `size` arguments, which is harmless but signals that boot-parameter-dependent configuration is unsupported here.
The reset path hardcodes the vector table base at `0x04000000`; if memory mapping differs, reset would jump to the wrong location.
LCD setup depends on `screen_bits` having the exact format and memory residency expected by the controller. A mismatch would produce blank or corrupted output.

## Test/Build Signals
Compile-time signals include successful resolution of MC68VZ328 register macros and `screen_bits` when `CONFIG_INIT_LCD` is enabled.
Link-time success depends on the board init path providing `init_dragen2()` and the reset hook symbol contract.
Runtime signals include successful Ethernet bring-up after CS8900 reset, reception of interrupts on `INT1`, visible LCD output with backlight and contrast enabled when configured, and reliable reboot behavior through `mach_reset`.
The absence of explicit logging or error handling means most validation is hardware-observational rather than self-reported by the code.
