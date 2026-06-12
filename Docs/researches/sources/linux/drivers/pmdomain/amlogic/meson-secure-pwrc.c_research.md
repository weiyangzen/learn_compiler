# Research: sources/linux/drivers/pmdomain/amlogic/meson-secure-pwrc.c

## Purpose
`meson-secure-pwrc.c` implements Amlogic secure-monitor controlled generic PM domains for newer Meson families. It delegates power state get/set operations to secure firmware instead of direct MMIO.

## Important APIs/Data Structures
Runtime structures are `struct meson_secure_pwrc`, `struct meson_secure_pwrc_domain`, `struct meson_secure_pwrc_domain_desc`, and `struct meson_secure_pwrc_domain_data`. The domain tables for A1, A4, A5, C3, S4, S6, S7, S7D, and T7 map dt-binding IDs to names, flags, parent domain IDs, and `pwrc_secure_is_off()`.

## Control Flow
Probe matches SoC data, finds the Meson secure-monitor node, obtains `meson_sm_firmware`, allocates domains and xlate arrays, initializes every named domain with genpd callbacks, turns on always-on domains if firmware reports them off, and registers each with `pm_genpd_init()`. A second pass adds declared parent-child subdomains. Power-on/off call `meson_sm_call()` with `SM_A1_PWRC_SET`; status calls `SM_A1_PWRC_GET`.

## Dependencies
The driver depends on OF, platform devices, generic PM-domain APIs, Meson secure-monitor firmware support, ARM SMCCC availability via Kconfig, and Amlogic power dt-binding IDs.

## Integration Points
Device-tree compatibles select the domain table. Consumers reference provider indexes via standard `power-domains`. Parent relationships in T7 and related tables become genpd subdomain links, so enabling a child can keep a parent domain active.

## Risks
Firmware is authoritative; failures are logged and mapped mostly to `-EINVAL`, losing detailed secure-monitor error causes. Missing table entries are skipped but still leave holes in onecell indexes. Always-on domains are forced on during probe if off, which can mask firmware boot-state issues. Parent indexes must be valid and initialized before `pm_genpd_add_subdomain()` or hierarchy setup can be wrong.

## Test/Build Signals
Build with `CONFIG_MESON_SECURE_PM_DOMAINS`, `MESON_SM`, and SMCCC. Runtime validation should cover firmware get/set calls, always-on domain correction, onecell holes, parent-child hierarchy, each compatible's domain count, and probe deferral when the secure monitor is unavailable.
