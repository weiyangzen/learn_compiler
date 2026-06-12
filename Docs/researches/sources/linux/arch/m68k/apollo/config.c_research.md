# Research: sources/linux/arch/m68k/apollo/config.c

## Purpose
Performs Apollo machine discovery and setup, including model-specific physical address wiring, timer scheduling, RTC access, reset behavior, and model reporting.

## Important APIs/Data Structures
Key globals include physical base addresses for serial, RTC, PIC, CPU control, timer, and `apollo_model`. Main functions are `apollo_parse_bootinfo()`, `config_apollo()`, `dn_setup_model()`, `dn_sched_init()`, `dn_timer_int()`, `dn_dummy_hwclk()`, and `dn_get_model()`.

## Control Flow
Bootinfo parsing captures the machine model. `dn_setup_model()` selects model-specific peripheral base addresses or panics for unsupported models. `config_apollo()` installs machine hooks, initializes CPU control state, and clears the DMA translation table. `dn_sched_init()` programs the timer hardware and requests the timer IRQ, whose handler advances jiffies and heartbeat logic. RTC reads/writes directly access the platform RTC registers.

## Dependencies
Depends on Apollo bootinfo tags, `asm/apollohw.h` register mappings, Linux IRQ and RTC APIs, and `dn_ints.c` for IRQ controller setup.

## Integration Points
This is the Apollo equivalent of the Amiga/Atari config files, supplying the `mach_*` callbacks consumed by the generic m68k architecture layer.

## Risks
Unsupported or unknown models panic immediately. Reset is a dummy infinite loop after a serial message, so it is not a true hardware reboot path. Much of the setup relies on exact hard-coded physical addresses.

## Test/Build Signals
Built for Apollo only. Validation includes correct model identification, timer interrupts, RTC read/write behavior, and platform bring-up on supported DN3000/DN3010/DN3500/DN4000 systems.
