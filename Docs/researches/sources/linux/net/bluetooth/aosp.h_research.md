# Research: sources/linux/net/bluetooth/aosp.h

## Purpose
`aosp.h` declares the AOSP Bluetooth extension hooks and provides no-op or unsupported stubs when the feature is disabled.

## Important APIs/data structures
It exposes `aosp_do_open()`, `aosp_do_close()`, `aosp_has_quality_report()`, and `aosp_set_quality_report()`. The functions operate on `struct hci_dev`, supplied by Bluetooth HCI core headers included before this header by users.

## Control flow
When `CONFIG_BT_AOSPEXT` is enabled, the header declares real functions implemented in `aosp.c`. Otherwise, open and close become empty inline functions, quality-report detection returns false, and set-quality-report returns `-EOPNOTSUPP`.

## Dependencies
The header depends on the Kconfig symbol `CONFIG_BT_AOSPEXT` and on callers having visibility of `struct hci_dev`, `bool`, and error constants. It does not include HCI headers itself.

## Integration points
This header lets common HCI paths call AOSP hooks unconditionally while preserving builds without `aosp.o`. In this subset, `Makefile` conditionally includes `aosp.o` and `aosp.c` provides the enabled implementation.

## Risks
Because disabled stubs silently no-op open/close, callers must rely on `aosp_has_quality_report()` or return values rather than assuming the feature exists. Adding new API here requires matching stubs to avoid link failures in disabled configurations.

## Test/build signals
Build both `CONFIG_BT_AOSPEXT=y` and disabled configurations. Disabled builds should not require `aosp.o`; enabled builds should resolve all declarations to the real implementation.
