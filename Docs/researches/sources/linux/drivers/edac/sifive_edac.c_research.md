# Research: sources/linux/drivers/edac/sifive_edac.c

## Purpose
- Registers a minimal EDAC device that converts SiFive cache-controller ECC notifier events into EDAC CE/UE reports.
- Wraps platform-independent EDAC bookkeeping around the SiFive ccache error notifier chain.

## Important APIs/Data Structures
- `struct sifive_edac_priv`: holds the notifier block and the registered `edac_device_ctl_info`.
- `ecc_err_event()`: notifier callback that maps `SIFIVE_CCACHE_ERR_TYPE_CE` and `SIFIVE_CCACHE_ERR_TYPE_UE` into EDAC corrected or uncorrected events.
- `ecc_register()` / `ecc_unregister()`: encapsulate EDAC-device allocation, registration, notifier subscription, and teardown.
- `sifive_pdev`: synthetic platform device created by module init for the driver to attach its EDAC object to.

## Control Flow
- Module init creates a simple platform device named `sifive_edac` and immediately calls `ecc_register()` against it.
- `ecc_register()` allocates private state, sets the notifier callback, allocates an EDAC device with a single instance/block, fills names, registers it with the EDAC core, and then subscribes to `register_sifive_ccache_error_notifier()`.
- When the notifier fires, `ecc_err_event()` receives a message string pointer and an event code; it forwards CE or UE to EDAC with that message.
- Module exit calls `ecc_unregister()` to detach from the notifier chain and remove the EDAC device, then unregisters the synthetic platform device.

## Dependencies
- Depends on `<soc/sifive/sifive_ccache.h>` for notifier registration and error-type constants.
- Uses `edac_module.h` and the EDAC device core only.
- Does not probe real hardware resources directly; all hardware-facing work is delegated to the SiFive ccache subsystem.

## Integration Points
- Integrates through the SiFive ccache notifier chain instead of MMIO polling or interrupts managed locally.
- Creates its own platform device with `platform_device_register_simple()`, so it is module-self-contained rather than DT or PCI matched.

## Risks
- Because it relies entirely on external notifier semantics, any change in the message pointer lifetime or event-code contract would affect EDAC reporting directly.
- The synthetic platform-device model is simple but unusual; if platform-device registration fails, the whole EDAC bridge is unavailable.
- There is no extra filtering or deduplication of notifier events here.

## Test/Build Signals
- Successful init requires both synthetic platform-device registration and EDAC-device registration.
- No injection path is provided locally; validation depends on SiFive ccache fault injection or real notifier events.
- The small size and notifier-only design make this file mostly a glue layer rather than a hardware decoder.
