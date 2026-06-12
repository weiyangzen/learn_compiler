# Research: sources/linux/drivers/mfd/twl4030-power.c

## Purpose
This platform driver configures TWL4030 power-management scripts, resource remapping, wake/sleep/warm-reset sequences, and optional system power-off behavior.

## Important APIs/Data Structures
Static macros build PM bus script instructions and resource remap entries. `res_config_addrs[]` maps resource IDs to PM receiver configuration offsets. Script helpers write four-byte instructions into PM master memory and link sequence registers. `twl4030_remove_script()` is exported for disabling configured script entry points.

## Control Flow
Probe unlocks PM master protected registers, obtains platform or OF match power data, loads scripts sequentially starting at `twl4030_start_script_address`, configures resources, optionally ensures `SEQ_OFFSYNC` and assigns `pm_power_off`, then relocks PM master. Script loading validates memory bounds, writes instructions, and configures the appropriate warm-reset, wakeup, or sleep sequence pointer. Resource configuration updates device group, type/type2, and sleep/off remap fields.

## Dependencies
The driver depends on TWL core I2C helpers, platform devices, OF match data, PM power-off hooks, machine type helpers for legacy OMAP quirks, and public TWL power data structures from `linux/mfd/twl.h`.

## Integration Points
Device tree compatibles select generic reset/idle/quirk configurations. Boards can provide platform power data and board resource overrides. `pm_power_off` calls `twl4030_power_off()`, which disables charger/VBUS start sources and writes `PWR_DEVOFF`.

## Risks
Power script order matters; the code warns when a sleep script is loaded before wakeup scripts because some boards can fail boot. Protected register unlocking/relocking must succeed or later writes are unsafe. `twl4030_power_use_poweroff()` dereferences `node` in some checks, so platform-data-only use needs care around NULL OF nodes. Global `pm_power_off` ownership is legacy and shared.

## Test/Build Signals
Signals include successful protected unlock/relock, absence of script-size errors, expected PM sequence register values, resource remap writes, selected OF configuration matching, and actual power-off behavior on wired boards.
