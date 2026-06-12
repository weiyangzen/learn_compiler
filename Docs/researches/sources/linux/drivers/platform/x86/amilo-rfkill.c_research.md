# Research: sources/linux/drivers/platform/x86/amilo-rfkill.c

## Purpose

`amilo-rfkill.c` provides WLAN rfkill support for selected Fujitsu-Siemens Amilo laptops. It detects supported models by DMI and registers a platform rfkill device whose `set_block` implementation uses model-specific legacy hardware control paths.

## Important APIs/Data Structures

- `amilo_a1655_rfkill_set_block()` sends i8042 command `A1655_WIFI_COMMAND` with on/off parameters.
- `amilo_m7440_rfkill_set_block()` writes two I/O ports and verifies the new state by reading them back.
- `amilo_rfkill_id_table[]` maps DMI vendor/board matches to the correct `struct rfkill_ops`.
- `amilo_rfkill_probe()` allocates and registers the WLAN rfkill device.
- `amilo_rfkill_init()` registers the platform driver and creates a simple platform device only on matching DMI systems.

## Control Flow

Module init first checks DMI. If no listed Amilo model matches, init returns `-ENODEV`. On matching systems it registers the platform driver, creates a simple platform device, and lets probe allocate an rfkill device named after `KBUILD_MODNAME`. The selected rfkill operations come directly from the DMI match's `driver_data`.

When userspace blocks or unblocks WLAN, the rfkill core calls the selected `.set_block` callback. A1655/L1310 systems lock the i8042 controller, issue the firmware command, and unlock. M7440 systems write the expected values to ports `0x118f` and `0x118e` and return `-EIO` if readback differs. Module exit unregisters the platform device and driver.

## Dependencies

The file depends on DMI matching, platform device/driver registration, rfkill core APIs, i8042 command access, and raw port I/O. It has no project-local header dependencies.

## Integration Points

The exported behavior is a WLAN rfkill switch visible through the rfkill subsystem. Hardware integration is model-specific: either i8042 controller commands or direct I/O port writes. DMI is the only probe gate, so unsupported hardware is skipped before platform registration.

## Risks

The driver relies on reverse-engineered legacy control values and has no generic capability discovery. Direct port writes are limited to known DMI matches but still carry platform risk if DMI data is wrong. The A1655 path trusts i8042 command return status without independent readback. The M7440 path verifies only that the two I/O ports echo expected values, not that radio hardware actually changed state.

## Test/Build Signals

Build signals include rfkill, i8042, DMI, and platform driver support. Runtime success means matching DMI systems load the module, create one WLAN rfkill device, and return success for block/unblock operations. Negative tests should verify nonmatching DMI returns `-ENODEV` and M7440 readback mismatch reports `-EIO`.
