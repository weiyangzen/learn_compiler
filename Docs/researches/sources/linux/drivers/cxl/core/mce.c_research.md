# Research: sources/linux/drivers/cxl/core/mce.c

## Purpose
This file adds optional machine-check handling for CXL memory devices. It listens for MCE decode notifications, maps the reported physical address to a CXL cache-alias address when possible, and offlines the aliased page so the standard CPU-side MCE handling is complemented by a CXL-aware alias takedown.

## Important APIs and Data Structures
The core routine is `cxl_handle_mce()`, installed as a `struct notifier_block` callback.

The notifier is expected to live inside `struct cxl_memdev_state` as `mce_notifier`, and `container_of()` is used to recover the memdev state from the notifier pointer.

The public entry point is `devm_cxl_register_mce_notifier()`, with managed teardown handled by `cxl_unregister_mce_notifier()`.

## Control Flow
`devm_cxl_register_mce_notifier()` fills the notifier callback and priority, registers it on the MCE decode chain, and registers a devm cleanup action that later unregisters it.

When an MCE arrives, `cxl_handle_mce()` first rejects unusable or missing addresses and also exits early if the memdev has no endpoint.

It then extracts the SPA from the MCE address, validates that the SPA resolves to a valid PFN, and asks `cxl_port_get_spa_cache_alias()` for an aliased SPA.

If alias translation succeeds, the alias PFN is passed to `memory_failure()`. On successful offlining, `set_mce_nospec()` is also applied to the alias PFN.

## Dependencies
This file depends on `struct cxl_memdev_state` layout as created in `mbox.c` and used by `memdev.c`.

It relies on CXL port alias translation through `cxl_port_get_spa_cache_alias()`, which is outside this file but clearly part of the broader CXL topology layer.

Kernel subsystem dependencies are the MCE notifier chain, page/PFN validation, `memory_failure()`, and `set_mce_nospec()`.

## Integration Points
`mbox.c` calls `devm_cxl_register_mce_notifier()` from `cxl_memdev_state_create()`, so MCE support becomes part of memdev-state bring-up rather than a separate registration path.

The callback uses the memdev’s `endpoint` pointer, so it integrates directly with runtime topology established elsewhere in the CXL core.

## Risks
The alias-offline path only runs if the alias address resolves to a valid PFN. Any topology mismatch or alias-translation failure silently degrades to the standard MCE handler only.

This code assumes the notifier embedded in `cxl_memdev_state` remains valid for the lifetime of the registration. That is reasonable with devm-managed lifecycle, but still tightly couples notifier lifetime to device teardown correctness.

## Test and Build Signals
There are no tests here.

Primary runtime signals are `dev_emerg()` messages when an aliased SPA is offlined and the presence or absence of `CONFIG_CXL_MCE` support as wired through the companion header.
