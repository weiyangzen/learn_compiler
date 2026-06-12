# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_dbgfs.c

## Purpose
This file orchestrates per-device debugfs state. It creates a persistent device directory and config dump, then adds or removes non-persistent PF-only entries such as firmware counters, heartbeat, PM, CNV errors, and telemetry/TL debug views as the device goes up or down.

## Important APIs/Data Structures
Important APIs are `adf_dbgfs_init()`, `adf_dbgfs_exit()`, `adf_dbgfs_add()`, and `adf_dbgfs_rm()`. The important data is the derived device-directory name and the PF/VF distinction that gates non-persistent entries.

## Control Flow
Persistent setup happens during probe and survives runtime restarts. Non-persistent add/remove is tied to device runtime state so files that need a started PF only exist while valid. VF devices intentionally skip these extra files.

## Dependencies
It depends on debugfs plus the specialized debugfs helpers from the config, firmware-counter, heartbeat, PM, CNV, and TL subsystems.

## Integration Points
It is the single coordination point for several narrower debugfs features, keeping family code from having to know their individual lifecycles.

## Risks
The main risk is mixing up persistent and non-persistent files, which can expose invalid state across restart cycles. Another risk is assuming VF parity with PF observability when the file explicitly omits PF-only entries for VFs.

## Test/Build Signals
Signals are visible debugfs directories/files and clean removal across lifecycle transitions. There are no self-tests.
