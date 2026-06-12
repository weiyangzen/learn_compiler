# Research: sources/linux/drivers/scsi/libsas/sas_expander.c

## Purpose

`sas_expander.c` implements SAS expander discovery, SMP command execution, expander PHY inventory, route-table configuration, topology validation, hotplug/broadcast-change revalidation, and SMP passthrough handling for expander remote PHYs.

## Important APIs/Data Structures

- SMP execution: internal `smp_execute_task_sg()` and `smp_execute_task()` issue SMP requests through low-level SAS task execution with timeout/retry handling.
- Expander inventory: `sas_ex_general()`, `sas_ex_manuf_info()`, `sas_expander_discover()`, `sas_ex_phy_discover()`, and `sas_set_ex_phy()` populate `struct expander_device` and `struct ex_phy`.
- Discovery entry points: `sas_discover_root_expander()`, internal `sas_discover_expander()`, `sas_ex_discover_devices()`, `sas_ex_discover_dev()`, `sas_ex_discover_end_dev()`, and `sas_ex_discover_expander()`.
- Routing/topology: `sas_configure_routing()`, `sas_disable_routing()`, `sas_configure_parent()`, `sas_configure_phy()`, `sas_check_ex_subtractive_boundary()`, and parent topology checks.
- Revalidation/hotplug: `sas_ex_revalidate_domain()`, `sas_find_bcast_dev()`, `sas_find_bcast_phy()`, `sas_rediscover()`, `sas_rediscover_dev()`, and `sas_discover_new()`.
- External helpers: `sas_smp_phy_control()`, `sas_get_phy_attached_dev()`, `sas_find_attached_phy_id()`, `sas_ex_to_ata()`, and `sas_smp_handler()`.
- Key structures include `struct domain_device`, `struct expander_device`, `struct ex_phy`, SMP request/response structs, expander child/sibling lists, per-expander command mutex, and discovery topology state in `struct sas_discovery`.

## Control Flow

Expander discovery begins after a root or child expander domain device is identified. `sas_discover_expander()` notifies the low-level driver, reads REPORT GENERAL and manufacturer information, allocates `ex_phy` entries, discovers each PHY with SMP DISCOVER, validates subtractive and parent topology constraints, and then discovers attached devices.

SMP commands are serialized per expander by `dev->ex_dev.cmd_mutex`. `smp_execute_task_sg()` takes a runtime PM reference, allocates a slow SAS task, arms a timeout, calls the low-level driver's `lldd_execute_task()`, waits for completion, interprets success/underrun/overrun/undelivered statuses, aborts timed-out tasks, retries selected failures, and frees the task.

PHY discovery fills transport PHY attributes, attached SAS address, attached protocols, routing attributes, linkrates, virtual state, and change counts. Discovery then configures route tables up the parent chain, joins wide ports when multiple PHYs attach to the same SAS address, and creates either end-device, SATA/STP, or child-expander domain devices.

Breadth-first discovery walks expander levels using `port->disc.max_level` so deeper expanders are explored after parents. Route configuration includes REPORT ROUTE INFO lookups and CONFIGURE ROUTE INFO updates for table-routed parent PHYs.

Revalidation starts by finding the expander that originated BROADCAST(CHANGE), comparing expander and PHY change counts. For each changed PHY, it rediscovers the attached address/type, unregisters removed or replaced devices, handles wide-port partial removals, treats SAS/SATA type flutter as reset noise, and discovers newly attached devices.

`sas_smp_handler()` supports userspace BSG SMP passthrough. If no remote PHY is present it delegates to host SMP handling; otherwise it forwards request and response scatterlists through `smp_execute_task_sg()`.

## Dependencies

This file depends on libsas internals, SCSI transport SAS remote PHY/port APIs, SMP protocol frame layouts, libata/SATA hooks for STP devices, low-level SAS driver `lldd_execute_task`/`lldd_abort_task` callbacks, runtime PM, timers/completions, scatterlists, and endian/unaligned helpers.

## Integration Points

- `sas_discover.c` calls root expander discovery and domain revalidation.
- `sas_ata.c` is used for STP/SATA devices discovered behind expanders and for linkrate adjustment through `sas_smp_phy_control()`.
- Low-level SAS drivers execute SMP tasks and receive device-found/device-gone notifications.
- SCSI transport SAS receives expander rphy, expander PHY, and SAS port objects.
- Userspace tools can send SMP commands through BSG, which are handled by `sas_smp_handler()`.

## Risks

- SMP task timeout/abort behavior must cooperate with low-level drivers; failures can leave tasks in ambiguous ownership states.
- Route-table programming across parent expanders is topology-sensitive. Incorrect include/exclude updates can make devices unreachable or leave stale routes after hot-remove.
- Wide-port joining and partial removal rely on matching SAS addresses across PHYs; bugs can delete the wrong device or strand a port with no PHYs.
- Topology validation enforces SAS expander rules for direct, table, and subtractive routing. Relaxing checks can allow invalid domains; overstrict checks can disable working hardware.
- Revalidation races with ATA EH are partially filtered by `SAS_HA_ATA_EH_ACTIVE`; stale PHY snapshots during SATA recovery can otherwise cause false hotplug handling.
- Memory and reference lifetime spans domain devices, rphys, ports, child/sibling lists, and expander PHY arrays.

## Test/Build Signals

- Build success requires core libsas, SCSI transport SAS, SMP frame definitions, and optional SATA hooks.
- Runtime signals include REPORT GENERAL/DISCOVER/MANUFACTURER SMP success, expander PHY objects visible in sysfs, breadth-first discovery of multi-level domains, correct route configuration for table-routed expanders, and working BSG SMP passthrough.
- Hotplug tests should cover added, removed, replaced, and wide-port devices, BROADCAST(CHANGE) from nested/self-configuring expanders, and SATA flutter during reset.
- Failure tests should cover SMP timeouts, overrun/underrun responses, invalid routing topologies, second fanout expander rejection, and stale route removal.
