# Research: sources/linux/arch/m68k/include/asm/machdep.h

## Purpose
Defines the machine-dependent function-pointer interface that lets each m68k platform supply its own IRQ, clock, reset, storage, and hardware-description behavior.

## Important APIs/Data Structures
- Exports function pointers such as `mach_init_IRQ`, `mach_get_model`, `mach_hwclk`, `mach_reset`, `mach_hd_init`, `mach_heartbeat`, `mach_l2_flush`, and `mach_beep`.
- Declares generic entry points `hw_timer_init()`, `timer_heartbeat()`, and `config_BSP()`.

## Control Flow
- Platform setup code assigns the function pointers during boot.
- Generic arch code later calls through them for interrupts, RTC access, model reporting, resets, and optional heartbeat or L2 flush behavior.

## Dependencies
- Includes `linux/seq_file.h`, `linux/interrupt.h`, and `linux/time.h`.
- `timer_heartbeat()` is a real extern only under `CONFIG_HEARTBEAT`; otherwise it collapses to an empty inline.

## Integration Points
- This is the principal indirection layer between generic m68k arch code and per-machine implementations such as Mac, Sun3, Atari, or HP300 support.

## Risks
- Uninitialized function pointers would be catastrophic, so platform bring-up must populate them before generic callers run.
- The interface is broad and legacy, which can hide missing per-platform capabilities until late boot or shutdown paths.

## Test/Build Signals
- Build signal is successful linkage of platform setup files that assign these hooks.
- Runtime validation includes model reporting, IRQ initialization, RTC access, reboot/poweroff, and optional heartbeat behavior.
