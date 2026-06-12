# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sysfs.c

## Purpose
Implements generic device sysfs controls for up/down state, enabled services, PM idle support, auto-reset, and other top-level operational knobs.

## Important APIs/Data Structures
The file defines multiple sysfs `show`/`store` handlers; visible examples include `state`, `cfg_services`, and `pm_idle_enabled` attributes.

## Control Flow
Each handler resolves `adf_accel_dev` from the PCI device, validates busy/reset conditions where needed, reads or updates config values, and for state transitions delegates to `adf_dev_up`/`adf_dev_down`. Service reconfiguration is only allowed while the device is down and updates both persisted config and derived capability masks.

## Dependencies
Depends on config-store helpers, device-manager helpers, hardware capability callbacks, and the global lifecycle functions in `adf_init.c`.

## Integration Points
Forms the user-facing control plane for generic QAT device management in sysfs.

## Risks
User-triggered state changes can race with reset/use checks if callers rely on stale assumptions. Incorrect service-string parsing or capability recomputation can also leave configuration inconsistent.

## Test/Build Signals
Correct sysfs reads/writes, visible device state transitions, and matching capability masks are the main signals.
