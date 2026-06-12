# Research: sources/linux/arch/powerpc/platforms/pseries/power.c

## Purpose
This file exposes the `auto_poweron` policy knob that controls whether pseries should request the UPS-aware power-off RTAS service and enable automatic restart after power returns.

## Important APIs/Data Structures
- Global `rtas_poweron_auto`: simple platform state consulted later by `setup.c` during power-off.
- `auto_poweron_show()` / `auto_poweron_store()`: sysfs attribute callbacks.
- `power_kobj` and `attr_group`: kobject/sysfs registration state when generic PM sysfs is not present.

## Control Flow
If `CONFIG_PM` is disabled, `pm_init()` creates a top-level `power` kobject and installs the attribute group during core init. If `CONFIG_PM` is enabled, `apo_pm_init()` instead adds the `auto_poweron` file to the existing global `power_kobj` during device init. Runtime writes parse `0` or `1` and update the global flag; invalid input returns `-EINVAL`.

## Dependencies
It depends on generic sysfs/kobject helpers and the external `power_kobj` symbol provided by the PM core when `CONFIG_PM` is enabled. The only platform coupling is the shared `rtas_poweron_auto` variable used elsewhere in pseries shutdown logic.

## Integration Points
The sysfs attribute is the direct user-space integration point. The indirect integration point is `setup.c:pseries_power_off()`, which checks `rtas_poweron_auto` to choose between normal `power-off` and `ibm,power-off-ups`.

## Risks
This is intentionally simple, but it exposes global power policy without any persistence beyond the running kernel. The non-`CONFIG_PM` path creates its own top-level `power` kobject, which must stay consistent with broader PM expectations.

## Test/Build Signals
The build signals are the mutually exclusive pseries initcalls under `CONFIG_PM`. Runtime validation is trivial: the `auto_poweron` sysfs file exists, accepts only `0`/`1`, and changes shutdown behavior on systems implementing `RTAS_FN_IBM_POWER_OFF_UPS`.
