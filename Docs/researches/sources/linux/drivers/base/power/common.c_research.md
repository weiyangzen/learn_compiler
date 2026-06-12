# Research: sources/linux/drivers/base/power/common.c

## Purpose
This file provides shared device-power-management helpers outside the main suspend/resume state machine. Its two main jobs are managing per-device PM subsystem data and attaching devices to power domains, including multi-domain attachment with device links and OPP coupling.

## Important APIs/Data Structures
- PM subsys-data lifetime:
  `dev_pm_get_subsys_data()`, `dev_pm_put_subsys_data()`.
- PM-domain attachment APIs:
  `dev_pm_domain_attach()`, `dev_pm_domain_attach_by_id()`, `dev_pm_domain_attach_by_name()`, `dev_pm_domain_attach_list()`, `devm_pm_domain_attach_list()`, `dev_pm_domain_detach()`, `dev_pm_domain_detach_list()`.
- Misc PM-domain helpers:
  `dev_pm_domain_start()`, `dev_pm_domain_set()`, `dev_pm_domain_set_performance_state()`.
- Data structures used here:
  `struct pm_subsys_data`, `struct dev_pm_domain_list`, and `struct dev_pm_domain_attach_data`.

## Control Flow
- `dev_pm_get_subsys_data()` allocates a candidate `pm_subsys_data`, then under `dev->power.lock` either increments an existing object’s refcount or installs the new one and initializes PM clock support.
- `dev_pm_put_subsys_data()` decrements the refcount under lock and frees the object only when the last reference drops.
- `dev_pm_domain_attach()` is the single-domain helper:
  it exits if a PM domain is already present, tries ACPI attach first, falls back to generic PM domain attach, and remembers whether detach should power the device off.
- `dev_pm_domain_attach_by_id()` and `_by_name()` are multi-domain entry points that return virtual devices attached to specific PM domains.
- `dev_pm_domain_attach_list()` is the richest path:
  it counts domains from OF data or explicit names, allocates arrays for attached devices, device links, and OPP tokens, attaches to each PM domain, optionally configures required OPP relationships, optionally creates device links, and unwinds all earlier attachments on any failure.
- `devm_pm_domain_attach_list()` wraps the list attach with a devres cleanup action.
- `dev_pm_domain_detach_list()` tears down OPP config, device links, and PM-domain attachments for every attached domain device.

## Dependencies
- Generic PM domains (`genpd_*` helpers), ACPI PM-domain attach, OF power-domain enumeration, device links, and PM OPP configuration.
- PM clock initialization through `pm_clk_init()`.
- Driver core locking via `dev->power.lock`.

## Integration Points
- Probe paths for subsystems and drivers use these helpers to connect devices to PM domains before binding completes.
- Multi-domain users can get virtual devices back and then create or manage device links independently.
- `dev_pm_domain_set()` updates callback visibility by invoking `device_pm_check_callbacks()` after changing `dev->pm_domain`.
- Performance-state requests are routed through the currently attached PM domain if it supports scaling.

## Risks
- The code assumes callers synchronize PM-domain attach/detach against active PM callbacks; violating that contract risks use-after-detach behavior.
- Multi-domain attach packs three arrays into one allocation block; pointer arithmetic is compact but easy to break during maintenance.
- Partial attach failure unwinding spans OPP config, device links, and detach callbacks, so ordering mistakes would leak state or power dependencies.
- `dev_pm_domain_set()` warns if callers try to change PM domains on a bound device, reinforcing a strict lifecycle rule.

## Test/Build Signals
- Strong runtime signals include:
  probe-time attach on ACPI and OF systems, named vs index-based domain attachment, list attachment with and without device links, and detach on remove.
- Multi-domain paths should be exercised with `PD_FLAG_REQUIRED_OPP`, `PD_FLAG_DEV_LINK_ON`, and `PD_FLAG_NO_DEV_LINK`.
- Refcount behavior for `pm_subsys_data` is best validated by repeated create/destroy or layered users sharing the same device.
