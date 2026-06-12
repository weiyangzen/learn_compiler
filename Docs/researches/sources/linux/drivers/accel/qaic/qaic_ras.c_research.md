# Research: sources/linux/drivers/accel/qaic/qaic_ras.c

## Purpose
Implements QAIC RAS event intake on the `QAIC_STATUS` MHI channel, converts little-endian syndrome payloads into host format, logs decoded hardware faults, tracks CE/UE counters, and exposes those counters in sysfs.

## Important APIs/Data Structures
`struct ras_data` is the fixed protocol message with a 64-byte source-specific syndrome payload. The syndrome unions are modeled by source-specific structs like `pcie_syndrome`, `ddr_syndrome`, and `tsens_syndrome`. Public entry points are `qaic_ras_register()` and `qaic_ras_unregister()`.

## Control Flow
MHI probe prepares the channel, posts one receive buffer, and creates the `ce_count`, `ue_count`, and `ue_nonfatal_count` sysfs attributes. Completed messages are endian-swapped by `ras_msg_to_cpu()`, validated and decoded by `decode_ras_msg()`, then requeued for the next event. Fatal uncorrectable errors trigger `mhi_soc_reset()`, while nonfatal events only log and increment counters.

## Dependencies
Uses MHI transfer APIs, PCI device logging/state, sysfs attribute groups, and QAIC root-device storage for counter fields and the `ras_ch` pointer.

## Integration Points
Registered from `qaic_drv.c` during module init. The sysfs files live directly on the PCI device, separate from the accelerator DRM sysfs created in `qaic_sysfs.c`. Device reset behavior feeds back into the main QAIC reset path through `mhi_soc_reset()`.

## Risks
The parser trusts the 64-byte syndrome blob layout after source dispatch, so a firmware protocol mismatch would misdecode fields. Fatal UE handling resets the SoC immediately, making log ordering and buffer requeueing sensitive. Counter saturation is deliberately capped at `UINT_MAX`, so long-lived devices stop incrementing after overflow.

## Test/Build Signals
Builds whenever QAIC RAS support is linked. Runtime signals are the presence of the three sysfs counter files, decoded kernel log messages on injected hardware faults, and automatic reset on UE-class events.
