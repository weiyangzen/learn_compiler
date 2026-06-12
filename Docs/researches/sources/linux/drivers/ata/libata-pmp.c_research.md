# Research: sources/linux/drivers/ata/libata-pmp.c

## Purpose
`libata-pmp.c` implements libata support for SATA Port Multipliers (PMPs). It handles PMP register access, GSCR discovery/configuration, fan-out link initialization, vendor-specific quirks, and a PMP-aware error-handling loop that coordinates recovery of the upstream host link, the PMP itself, and each downstream link.

## Important APIs/Data Structures
- `const struct ata_port_operations sata_pmp_port_ops`: PMP-capable port-ops template layered on top of `sata_port_ops`. It swaps the reset hooks to `.pmp_reset.*` variants and uses `sata_pmp_error_handler`.
- `sata_pmp_read()` / `sata_pmp_write()`: internal ATA taskfile wrappers that issue `ATA_CMD_PMP_READ` and `ATA_CMD_PMP_WRITE` via `ata_exec_internal()` against the PMP control device.
- `sata_pmp_scr_read()` / `sata_pmp_scr_write()`: exported SCR accessors for downstream PMP links, used by generic SATA code when the target link is not the host link.
- `sata_pmp_qc_defer_cmd_switch(struct ata_queued_cmd *qc)`: exported queue-defer helper for command-switching PMPs. It serializes link ownership through `ap->excl_link` and `ap->nr_active_links`.
- `sata_pmp_attach(struct ata_device *dev)`: exported attach path that validates topology, reads GSCR registers into `dev->gscr`, configures the multiplier, allocates `ap->pmp_link[]`, installs quirks, and invokes optional low-level `pmp_attach`.
- `sata_pmp_error_handler(struct ata_port *ap)`: exported PMP-specific EH entry point.
- PMP metadata and state are carried through `dev->gscr`, `ap->pmp_link`, `ap->nr_pmp_links`, and per-link `struct ata_eh_context`.

## Control Flow
Normal attachment starts in `sata_pmp_attach()`. It rejects unsupported hosts, nested PMPs, or non-zero `devno` usage, then temporarily assigns `link->pmp = SATA_PMP_CTRL_PORT`. It reads selected GSCR registers with `sata_pmp_read_gscr()`, validates and configures the PMP in `sata_pmp_configure()`, allocates and initializes downstream `ata_link` objects through `sata_pmp_init_links()`, publishes `ap->nr_pmp_links`, applies vendor/devid quirks in `sata_pmp_quirks()`, notifies any low-level `pmp_attach()` callback, and seeds downstream link speed state with `sata_link_init_spd()`.

Steady-state register access flows through `sata_pmp_scr_read()` and `sata_pmp_scr_write()`, which gate register numbers and map ATA internal command failures to `-EIO`. For command-switching hardware, `sata_pmp_qc_defer_cmd_switch()` ensures only one downstream link dispatches at a time and implements a round-robin style exclusion handoff using `ap->excl_link`.

The error path is the core of the file. `sata_pmp_error_handler()` runs generic autopsy/reporting and then calls `sata_pmp_eh_recover()`. That routine first falls back to normal `ata_eh_recover()` if no PMP is currently attached, allowing hotplugged PMPs to be discovered. Once a PMP exists, it:
- recovers the PMP control device with `sata_pmp_eh_recover_pmp()`, which can reset, revalidate, speed down, detach, or disable the PMP;
- disables asynchronous notification temporarily to avoid recovery races;
- clears/normalizes disabled downstream links via `sata_pmp_eh_handle_disabled_links()`;
- recovers downstream links with `ata_eh_recover()` using `.pmp_reset` ops;
- re-enables notification if supported and safe;
- checks `GSCR_ERROR`/PHY change bits and retries recovery or disables links using `sata_pmp_handle_link_fail()`.

If a PMP becomes irrecoverable, `sata_pmp_detach()` tears down live downstream state, cancels deferred work, detaches child devices, clears `ap->nr_pmp_links`, and resets `link->pmp`.

## Dependencies
- Generic libata infrastructure from `"libata.h"` and `"libata-transport.h"`, especially `ata_exec_internal()`, `ata_eh_reset()`, `ata_eh_recover()`, `ata_eh_detach_dev()`, `ata_link_init()`, `ata_tlink_add()`, and the transport-facing link iteration macros.
- SATA helpers from `libata-sata.c`, including `sata_std_hardreset()`, `sata_link_hardreset()`, `sata_down_spd_limit()`, and link speed initialization routines.
- Kernel allocation and synchronization primitives such as `kzalloc_objs()`, spinlocks, and workqueue cancellation.
- Hardware-specific behavior is encoded through PMP GSCR bitfields, `ATA_FLAG_AN`, `ATA_DFLAG_AN`, and many `ATA_LFLAG_*` quirks.

## Integration Points
- The file is the glue between generic SATA SCR helpers and multipliers: host-link SCR requests stay in `libata-sata.c`, fan-out link requests are routed here.
- `sata_pmp_port_ops` is the integration surface for low-level host drivers that support PMPs.
- The attach/revalidate/detach logic interacts directly with generic EH (`ata_eh_*`), device enumeration (`ata_dev_read_id()`, `ata_dev_configure()` indirectly through recovery), and hotplug notification paths.
- Vendor quirks here materially alter reset policy, LPM policy, class assumptions, and whether certain downstream ports are disabled or never retried.

## Risks
- Recovery is multi-layered: upstream link, PMP control path, and downstream fan-out ports all have separate retry counters and failure modes. A bad quirk rule or missed state transition can strand links or cause repeated EH loops.
- `sata_pmp_quirks()` hardcodes vendor/devid behavior. Unsupported PMPs may function poorly until their specific reset/LPM/classification issues are encoded.
- Notification handling is fragile around resets; the code explicitly disables NOTIFY during recovery to avoid races, which means missed or repeated PHY events are a practical concern.
- Detach and disabled-link flows must keep deferred work, SCSI hotplug state, and EH action bits consistent. Incomplete teardown would leave stale child-link state behind.

## Test/Build Signals
- Exported symbols are `sata_pmp_port_ops`, `sata_pmp_qc_defer_cmd_switch`, and `sata_pmp_error_handler`, so build success requires compatible declarations throughout libata.
- Runtime logging is significant: configuration failures, GSCR mismatches, notification write errors, and repeated recovery retries all emit port/device messages that serve as the main diagnostic signal.
- The presence of vendor quirk branches and multiple retry loops implies the strongest validation signal is integration testing on real PMP hardware, especially hotplug, multi-link error recovery, and notification scenarios.
