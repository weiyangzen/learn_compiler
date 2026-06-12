# Research: sources/linux/drivers/pmdomain/ti/ti_sci_pm_domains.c

## Purpose
This driver creates generic PM domains for TI devices controlled by TI System Control Interface firmware. It turns genpd power operations into TI SCI device get/put calls and can set sleep constraints for wakeup and latency.

## Important APIs/data structures
- `struct ti_sci_genpd_provider` stores the TI SCI handle, device, list of discovered domains, and onecell data.
- `struct ti_sci_pm_domain` wraps a genpd with TI SCI device ID, exclusive/shared request mode, list node, and parent provider.
- `ti_sci_pd_power_on()` uses `get_device_exclusive()` or `get_device()`; `ti_sci_pd_power_off()` uses `put_device()`.
- `ti_sci_pd_xlate()` validates one or two DT arguments, selects the domain by device ID, and records the exclusive flag from the second argument.
- `ti_sci_pd_suspend()` optionally sets latency and wakeup constraints when firmware supports the constraint APIs.

## Control flow
Probe obtains a TI SCI handle, scans every node with a `power-domains` property, and collects domain IDs whose phandle points at this provider. It creates a unique genpd per observed TI SCI device ID, names it `pd:<id>`, records whether firmware says it is currently on, and initializes the genpd with that initial state. It then allocates an array sized to the maximum observed ID plus one, installs the custom xlate callback, maps each collected domain into the array by ID, and registers the onecell provider.

## Dependencies
The file depends on OF traversal, platform devices, generic PM domains, runtime PM/PM QoS, and `linux/soc/ti/ti_sci_protocol.h`. Sleep constraint handling depends on `CONFIG_PM_SLEEP` and firmware exposing `set_device_constraint` and `set_latency_constraint` callbacks.

## Integration points
Devicetree consumers reference the `ti,sci-pm-domain` provider with the TI SCI device ID and optional exclusive-request argument from `dt-bindings/soc/ti,sci_pm_domain.h`. Genpd power state maps directly to firmware device ownership. The provider sets `GENPD_FLAG_ACTIVE_WAKEUP` so wakeup-aware suspend behavior can be expressed.

## Risks
The probe discovers domains only by scanning existing `power-domains` references, so unreferenced firmware devices are not registered. `ti_sci_pd_xlate()` writes the exclusive flag into the shared domain object on each translation, so inconsistent consumers for the same ID could race or overwrite each other's request mode. Array sizing by maximum ID can allocate sparse arrays if IDs are large. Constraint APIs use milliseconds while PM QoS is in microseconds, so precision is truncated.

## Test/build signals
Build requires `CONFIG_TI_SCI_PM_DOMAINS` and TI SCI protocol support. Runtime signals include provider registration, successful firmware `get_device`/`put_device` calls, correct behavior for exclusive/shared DT arguments, and suspend logs for latency or wakeup constraints when enabled.
