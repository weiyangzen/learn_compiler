# Research: sources/linux/drivers/pmdomain/core.c

## Purpose
This file is the generic PM domain core. It implements registration, removal, device attachment, subdomain links, runtime/system sleep callbacks, performance-state propagation, OF provider lookup, sync-state handling, debugfs reporting, and late power-off of unused domains for `struct generic_pm_domain`.

## Important APIs/Data Structures
Key exported APIs include `pm_genpd_init`, `pm_genpd_remove`, `pm_genpd_add_device`, `pm_genpd_remove_device`, `pm_genpd_add_subdomain`, `pm_genpd_remove_subdomain`, `of_genpd_add_provider_simple`, `of_genpd_add_provider_onecell`, `of_genpd_del_provider`, `of_genpd_add_device`, `of_genpd_add_subdomain`, `of_genpd_remove_subdomain`, `of_genpd_remove_last`, `genpd_dev_pm_attach`, `genpd_dev_pm_attach_by_id`, `genpd_dev_pm_attach_by_name`, `of_genpd_parse_idle_states`, `of_genpd_sync_state`, `dev_pm_genpd_set_performance_state`, `dev_pm_genpd_set_hwmode`, `dev_pm_genpd_get_hwmode`, `dev_pm_genpd_rpm_always_on`, `dev_pm_genpd_is_on`, and notifier helpers.

The main state is in `struct generic_pm_domain`, with per-device `struct generic_pm_domain_data`, timing data in `struct gpd_timing_data`, parent/child `struct gpd_link`, and OF provider records in `struct of_genpd_provider`. The global `gpd_list` tracks registered domains, `of_genpd_providers` maps device-tree nodes to domains, and `genpd_lock_ops` selects mutex, spinlock, or raw spinlock behavior based on domain flags.

## Control Flow
`pm_genpd_init` initializes list heads, lock type, runtime/system PM operations, state accounting, default power states, provider device metadata, and global list/debugfs registration. Runtime suspend calls the device PM callback stack, invokes optional domain stop hooks, measures suspend latency, then tries `genpd_power_off`. Runtime resume restores performance state, powers parents and the target domain through `genpd_power_on`, starts the device, and measures resume latency.

`genpd_power_off` refuses to power down while devices, subdomains, prepared system-sleep users, always-on flags, stay-on sync state, IRQ-safe constraints, or governor decisions require the domain to remain on. If power-off succeeds, it updates accounting and recursively tries parents. `genpd_power_on` powers parents first, calls domain power-on notifiers and callbacks, then marks the domain on. System sleep paths use prepare/noirq/complete callbacks to coordinate runtime PM status with genpd state.

OF provider registration adds provider devices to the `genpd_provider` bus, optionally parses OPP tables, then installs simple or onecell translation callbacks. Device attach parses `power-domains`, looks up the provider, creates virtual genpd devices for multi-domain consumers, sets required OPP links, and powers on domains when requested.

## Dependencies
The file depends on runtime PM, system suspend, PM QoS, OPP, OF phandle parsing, platform devices, debugfs, workqueues, notifiers, IDA allocation, CPU/cpuidle support for CPU domains, and the generic PM domain structures from `<linux/pm_domain.h>`. Optional behavior is guarded by `CONFIG_PM_GENERIC_DOMAINS_OF`, `CONFIG_CPU_IDLE`, and `CONFIG_DEBUG_FS`.

## Integration Points
SoC PM-domain drivers call `pm_genpd_init` and OF provider registration helpers after creating hardware-specific power callbacks. Bus and driver core code attach devices through `genpd_dev_pm_attach` or the named/id attach helpers. Governors in `governor.c` are called through `genpd->gov`. Block-control drivers use `dev_pm_genpd_add_notifier` to observe upstream domain transitions. Debug users read `/sys/kernel/debug/pm_genpd` files populated here.

## Risks
The domain lock hierarchy is subtle because device attach/remove, subdomain links, power transitions, notifiers, and sync-state all touch shared lists. Incorrect initial `is_off` or always-on flags can reject registration or leave hardware in an unexpected state. OF provider cleanup must precede `pm_genpd_remove`, or `has_provider` blocks removal. Multi-domain virtual devices add lifetime and detach complexity. Performance state propagation rolls back parent votes on errors, so parent/child state accounting must remain balanced. This source snapshot also shows truncated or duplicated text in some displayed chunks, which is a build-risk signal for this corpus.

## Test/Build Signals
Build with `CONFIG_PM_GENERIC_DOMAINS`, OF provider support, CPU idle, OPP, and debugfs combinations. Useful runtime tests include provider simple/onecell registration and deletion, single and multiple `power-domains` attachment, attach deferral, runtime suspend/resume with parent domains, subdomain add/remove, notifier registration/removal, sync-state powering off unused domains, required OPP votes, debugfs reads, and late `pd_ignore_unused` behavior.
