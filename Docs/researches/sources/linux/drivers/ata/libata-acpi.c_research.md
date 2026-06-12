# Research: sources/linux/drivers/ata/libata-acpi.c

## Purpose
`libata-acpi.c` is libata's ACPI integration layer for PATA and SATA devices. It binds ATA ports/devices to ACPI namespace objects, handles ACPI hotplug notifications and uevents, evaluates timing and taskfile methods such as `_GTM`, `_STM`, `_GTF`, and `_SDD`, coordinates ACPI power-state transitions for suspend/resume and runtime PM, and disables ACPI participation after repeated failures.

## Important APIs and Data Structures
- `struct ata_acpi_gtf`: packed seven-register representation of one ACPI `_GTF` taskfile.
- `struct ata_acpi_hotplug_context`: wraps ACPI hotplug callbacks with either an `ata_port *` or `ata_device *`.
- Namespace and hotplug helpers:
  - `ata_dev_acpi_handle()`
  - `ata_acpi_bind_port()`
  - `ata_acpi_bind_dev()`
  - `ata_acpi_handle_hotplug()`
  - `ata_acpi_dissociate()`
- ACPI method execution:
  - `ata_acpi_gtm()`
  - `ata_acpi_stm()`
  - `ata_dev_get_GTF()`
  - `ata_acpi_push_id()`
  - `ata_acpi_exec_tfs()`
  - `ata_acpi_run_tf()`
- Policy and state helpers:
  - `ata_acpi_gtm_xfermask()`
  - `ata_acpi_cbl_pata_type()`
  - `ata_acpi_port_power_on()`
  - `ata_acpi_set_state()`
  - `ata_acpi_on_resume()`
  - `ata_acpi_on_devcfg()`
  - `ata_acpi_on_disable()`
- Control knob: module parameter `ata_acpi_gtf_filter`, which seeds per-device filtering of sensitive ACPI-issued commands.

## Control Flow
Binding begins with `ata_acpi_bind_port()` and `ata_acpi_bind_dev()`. These functions decide whether the port/device should be associated with ACPI namespace nodes, compute SATA vs PATA addressing rules, pre-associate `struct device` instances with ACPI companions, cache `_GTM` timing data on ports when available, and install ACPI hotplug callbacks if the namespace node does not already own one.

When an ACPI dock/bay event arrives, `ata_acpi_handle_hotplug()` runs in ACPI notify context. Bus-check and device-check events mark the port hotplugged and freeze it for libata EH, while eject requests mark one device or all devices on the port as detached and schedule error handling; device removal waits for EH completion before returning.

The method-execution path is centered on `_GTF`. `ata_dev_get_GTF()` evaluates `_GTF`, validates that it returned a buffer of whole 7-byte taskfiles, and caches the raw ACPI object in `dev->gtf_cache`. `ata_acpi_exec_tfs()` iterates those taskfiles and feeds each into `ata_acpi_run_tf()`, which converts the register bytes into an `ata_taskfile`, filters dangerous or redundant commands through `ata_acpi_filter_tf()`, and executes permitted commands internally with `ata_exec_internal()`. Command results are treated in three classes: success, device rejection, or hard failure.

Resume and device-configuration hooks determine when those ACPI methods run. `ata_acpi_on_resume()` restores cached `_GTM` timing through `_STM` when available and pre-marks devices with `ATA_DFLAG_ACPI_PENDING` so `_GTF` will run later. `ata_acpi_on_devcfg()` executes `_SDD` first for SATA devices, then runs `_GTF`, clears the pending flag, and reissues IDENTIFY if any ACPI taskfile actually executed. If ACPI work fails once, the device gets `ATA_DFLAG_ACPI_FAILED`; if it fails again, the device is marked `ATA_DFLAG_ACPI_DISABLED` and ACPI is no longer used for it.

Power-state control is split by transport. `sata_acpi_set_state()` sets per-device ACPI D-states and handles runtime-PM restrictions for ATAPI/ZPODD devices. `pata_acpi_set_state()` follows the ACPI ordering requirement of powering the channel first on resume and last on suspend. `ata_acpi_port_power_on()` is called early in probing to force D0 on manageable ACPI-backed ports or SATA devices.

## Dependencies
- ACPI core for companion lookup, hotplug context installation, `_GTM/_STM/_GTF/_SDD` evaluation, and ACPI power management.
- libata core for taskfile conversion, internal ATA command execution, EH scheduling, IDENTIFY rereads, and cable/type helpers.
- SCSI device objects for user-space uevent routing.
- Optional ZPODD/runtime-PM interactions through helpers referenced in the suspend-state path.

## Integration Points
- Called from libata probe, resume, device-configuration, disable, and PM flows rather than acting as a standalone driver.
- Attaches ACPI semantics either to `ata_port` devices or to `ata_device` devices depending on `ATA_FLAG_ACPI_SATA`.
- Influences cable detection for PATA via `_GTM`-derived transfer masks in `ata_acpi_cbl_pata_type()`.
- Surfaces bay events to user space with `kobject_uevent_env()` using `BAY_EVENT=<event>`.

## Risks
- Firmware-provided `_GTF` commands can directly issue ATA commands, so the file maintains an explicit filter for transfer-mode changes, freeze locks, DIPM, and FPDMA features. Bad firmware outside those filters can still perturb device state.
- ACPI namespace binding differs between SATA and PATA. Misapplied `ATA_FLAG_ACPI_SATA` semantics would target the wrong ACPI object for power or method evaluation.
- `_STM` replays cached timing state from probe time during dissociation or resume; if firmware or hardware expectations changed since the snapshot, restored timing data may be stale.
- ACPI failures are tolerated once and then disable ACPI on the second failure. This protects I/O progress, but it can also mask intermittent firmware breakage after fallback.
- Hotplug event handling depends on libata EH scheduling and on whether a device-scoped or port-scoped notification was delivered; incorrect ACPI firmware event routing can detach too much or too little.

## Test and Build Signals
- The file is built as a reusable libata support unit and exports many symbols rather than registering a standalone driver.
- The module parameter `acpi_gtf_filter` provides direct runtime control over which classes of ACPI taskfiles are suppressed.
- Diagnostic output is concentrated around ACPI method failures, unexpected buffer sizes/types, filtered commands, and repeated-failure disablement, providing the main execution signals for these paths.
- The source contains explicit behavior splits for runtime PM, SATA vs PATA ACPI binding, and ZPODD-capable ATAPI devices, so test coverage needs those configurations to exercise the full state machine.
