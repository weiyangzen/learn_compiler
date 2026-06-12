# Research: sources/linux/drivers/dma/qcom/hidma_mgmt.h

## Purpose
This header defines the shared state and exported entry points for the Qualcomm HIDMA management subsystem. It gives the management core and sysfs layer a common representation of controller-wide configuration and runtime tunables.

## Important APIs/Data Structures
- `struct hidma_mgmt_dev` stores controller limits and policy fields: hardware version, outstanding transaction caps, request sizes, channel count, reset timeout, per-channel `priority` and `weight` arrays, MMIO base, sysfs `kobject` roots, and the owning `platform_device`.
- `hidma_mgmt_setup()` is declared as the central reprogramming function for management registers.
- `hidma_mgmt_init_sys()` is declared as the sysfs initialization routine that publishes both controller-wide and per-channel controls.

## Control Flow
- `hidma_mgmt_probe()` in `hidma_mgmt.c` populates `struct hidma_mgmt_dev` and then calls `hidma_mgmt_setup()` followed by `hidma_mgmt_init_sys()`.
- Later sysfs writes routed through `hidma_mgmt_sys.c` mutate fields in this structure and re-enter `hidma_mgmt_setup()` to push the new configuration into hardware.
- Because the structure owns the per-channel `kobject` roots, sysfs layout lifetime is tied directly to this header's state model.

## Dependencies
- Requires kernel types for MMIO pointers, resource sizes, `kobject`, and `platform_device`.
- Consumed by both `hidma_mgmt.c` and `hidma_mgmt_sys.c`.
- Assumes the management register layout and property schema implemented in the source files remain compatible with these fields.

## Integration Points
- Serves as the internal ABI between management probe/setup and sysfs mutation code.
- Exposes the minimal public surface of the HIDMA management subsystem inside this driver family.
- Any field added here becomes available for sysfs or debug exposure if companion code is extended.

## Risks
- This header exposes mutable controller policy state directly, so sysfs and probe paths can both change the same fields without a stronger abstraction boundary.
- Array fields such as `priority`, `weight`, and `chroots` are sized dynamically from firmware properties; misuse can produce channel-count-dependent bugs.

## Test/Build Signals
- Build signal: all HIDMA management sources depend on this header to agree on the structure layout and exported function signatures.
- Runtime signal: inconsistencies here would show up as broken sysfs setup, misprogrammed management registers, or invalid per-channel policy updates.

