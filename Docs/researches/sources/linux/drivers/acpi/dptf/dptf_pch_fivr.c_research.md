# Research: sources/linux/drivers/acpi/dptf/dptf_pch_fivr.c

## Purpose
Implements the Intel DPTF PCH FIVR participant driver that exposes firmware controls and status for PCH fully integrated voltage regulator switching frequencies through sysfs.

## Important APIs/Data Structures
- `struct pch_fivr_resp { u64 status; u64 result; }`: decoded result shape returned by firmware package methods.
- `pch_fivr_read()`: evaluates a firmware method, validates package shape, extracts two integers, and treats nonzero firmware status as failure.
- `PCH_FIVR_SHOW` and `PCH_FIVR_STORE` macros: generate sysfs accessors for ACPI methods `GFC0`, `GFC1`, `GEMI`, `GFCS`, `GFFS`, `RFC0`, and `RFC1`.
- `pch_fivr_attribute_group`: sysfs group `pch_fivr_switch_frequency`.
- Driver lifecycle: `pch_fivr_add()`, `pch_fivr_remove()`, and `pch_fivr_device_ids[]`.

## Control Flow
Probe begins in `pch_fivr_add()`. It resolves the ACPI companion, checks participant type `PTYP`, and only continues for the expected type `0x05`. It then creates the sysfs group and stores the ACPI device as driver data.

Sysfs reads call `pch_fivr_read()`, which evaluates the requested ACPI method, expects a package, extracts `status` and `result`, and returns the result value only when firmware reports success. Writes parse a user integer and invoke the matching ACPI simple method.

Removal simply drops the sysfs group.

## Dependencies
- ACPI method evaluation and package extraction.
- Platform-driver infrastructure.
- Sysfs attribute-group support.
- ACPI IDs and participant typing defined by platform firmware.

## Integration Points
- Binds as `dptf_pch_fivr` to selected `INTC10xx` ACPI IDs.
- Exposes a firmware-facing sysfs control surface rather than integrating with a generic kernel power-management framework.
- Shares DPTF participant conventions with the other drivers under `drivers/acpi/dptf`.

## Risks
- The driver trusts a very specific firmware contract: `PTYP == 0x05` and method packages shaped as two integers. Firmware divergence disables or breaks the interface.
- Writes directly forward user-provided values into firmware methods, so validation is limited to integer parsing.
- Error handling intentionally collapses many firmware failures to generic negative return codes, which can obscure diagnosis.

## Test/Build Signals
- Built when `CONFIG_DPTF_PCH_FIVR` is enabled.
- Successful probe is visible through the `pch_fivr_switch_frequency` sysfs group on matching devices.
- Read/write failures surface as sysfs I/O errors and can be correlated with missing/invalid ACPI methods or participant type mismatches.
