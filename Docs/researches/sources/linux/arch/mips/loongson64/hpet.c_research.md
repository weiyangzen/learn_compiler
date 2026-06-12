# Research: sources/linux/arch/mips/loongson64/hpet.c

## Purpose
- Implements RS780/SBX00 HPET clock-event and clocksource support for Loongson64 systems using a southbridge-side SMBus configuration path.

## Important APIs/Data Structures
- Low-level helpers `smbus_read()`/`smbus_write()` and `hpet_read()`/`hpet_write()` program HPET registers without a PCI driver.
- `setup_hpet_timer()` registers a per-CPU `clock_event_device`, while `init_hpet_clocksource()` registers `csrc_hpet`.

## Control Flow
- Initialization programs the HPET base address and decode bits through SMBus config space, then the timer code switches between periodic, oneshot, shutdown, and resume states while the IRQ handler clears status and calls the event handler.

## Dependencies
- Uses `loongson_sysconf.ht_control_base`, generic clockevent/clocksource APIs, per-CPU storage, and the optional `RS780_HPET` Kconfig path.

## Integration Points
- Activated from `loongson64/time.c` when `CONFIG_RS780_HPET` is enabled, providing an external timer alternative to the default CP0 count/compare path.

## Risks
- The Kconfig help is accurate: this file pokes hardware config space early and outside normal PCI ownership, so running it on the wrong bridge can be destructive.

## Test/Build Signals
- Relevant signals are HPET registration messages, a requested HPET IRQ, and stable periodic/oneshot timer behavior on RS780E hardware.
