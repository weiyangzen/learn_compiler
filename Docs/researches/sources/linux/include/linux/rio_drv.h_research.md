# Research: sources/linux/include/linux/rio_drv.h

## Purpose
This header provides RapidIO driver convenience services, mainly typed wrappers for local and remote configuration-space access, doorbell sending, and initialization helpers for mailbox/doorbell resources.

## Important APIs/data structures
It declares low-level local config accessors (`__rio_local_read_config_*`, `__rio_local_write_config_*`) and mport remote config accessors (`rio_mport_read_config_*`, `rio_mport_write_config_*`) for 8/16/32-bit widths. Inline wrappers expose local access through `rio_local_*`, device access through `rio_read_config_*`/`rio_write_config_*`, and doorbell send through `rio_send_doorbell`. It also contains resource initialization helpers such as `rio_init_mbox_res` and related doorbell resource setup in the remainder of the file.

## Control flow
Device config wrappers derive the host port, destination ID, and hopcount from `struct rio_dev`, then call the mport accessors. Local wrappers call the double-underscore local accessors. Doorbell wrappers send through the owning network's host port. Resource helpers zero and populate `struct resource` ranges/types for mailbox or doorbell use.

## Dependencies
The header includes kernel types, ioport resources, lists, errno, string helpers, and `linux/rio.h`, so it depends on the core RapidIO structures.

## Integration points
It integrates RIO device drivers with the RapidIO core by hiding common mport routing parameters and making config-space access resemble other bus driver APIs.

## Risks
The wrappers assume `rdev->net` and `rdev->net->hport` are valid and running. Width-specific access must match register requirements. Resource helpers initialize ranges only; callers still need resource ownership/request logic.

## Test/build signals
Build signals include RapidIO drivers compiling against wrapper APIs. Runtime signals include successful config-space reads/writes at all widths, correct doorbell delivery, and correct mailbox/doorbell resource range setup during driver probe.
