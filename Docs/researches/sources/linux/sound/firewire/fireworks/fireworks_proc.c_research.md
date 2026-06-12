# Research: sources/linux/sound/firewire/fireworks/fireworks_proc.c

## Purpose

Creates Fireworks ALSA proc diagnostics for clock state, firmware/hardware info, physical meters, and response queue occupancy.

## Important APIs and Data Structures

Entry point is `snd_efw_proc_init()`. Readers include `proc_read_clock()`, `proc_read_hwinfo()`, `proc_read_phys_meters()`, and `proc_read_queues_state()`. `get_phys_name()` labels metering groups.

## Control Flow

Initialization creates a `firewire` proc directory and four text nodes. Reads issue EFW commands for current hardware/clock/meter data, format channel groups and meter values, or compute response ring occupancy from push/pull pointers.

## Dependencies

Depends on ALSA info APIs, Fireworks command helpers, and state populated from hardware info during probe.

## Integration Points

Provides diagnostics for users and developers without changing stream state. It surfaces firmware metadata and live metering outside the hwdep binary interface.

## Risks

Proc output can be partial if command reads fail. The hardware-info group loop for phys-in prints `phys_out_grps` fields in the listed code, which may be a diagnostic bug. Queue occupancy is lockless and approximate.

## Test and Build Signals

Signals include readable `/proc/asound/card*/firewire/{clock,firmware,meters,queues}` entries and successful meter reads sized from probed physical channel counts.
