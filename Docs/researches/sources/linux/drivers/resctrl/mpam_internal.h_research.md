# Research: sources/linux/drivers/resctrl/mpam_internal.h

## Purpose

This header is the private contract for the MPAM driver. It defines the MSC topology model, feature and quirk bitmaps, monitor configuration/state, resctrl wrapper structures, helper APIs shared between MPAM device code and resctrl code, and the MMIO register offsets and bitfields used by the implementation.

## Important APIs/Data Structures

- `mpam_is_enabled()` wraps the `mpam_enabled` static key.
- `struct mpam_garbage` supports deferred freeing after SRCU readers drain.
- `struct mpam_msc` describes a physical MPAM System Component with MMIO mapping, accessibility, locks, RIS list, IRQ state, limits, quirks, and probe state.
- `struct mpam_props` stores feature bits and capability widths/counts.
- `enum mpam_device_features` enumerates partitioning, monitoring, priority, bandwidth, and PARTID narrowing capabilities.
- `enum mpam_device_quirks` and `struct mpam_quirk` describe hardware workarounds.
- `struct mon_cfg` and `struct msmon_mbwu_state` describe monitor filters and preserved MBWU state.
- `struct mpam_class`, `struct mpam_component`, `struct mpam_vmsc`, and `struct mpam_msc_ris` model the hierarchy exposed by firmware and hardware.
- `struct mpam_resctrl_dom`, `struct mpam_resctrl_res`, and `struct mpam_resctrl_mon` bridge MPAM classes/components to generic resctrl resources and domains.

## Control Flow

The header itself has no driver flow, but it defines the locking and API expectations used by the C files. `mpam_mon_sel_lock()` currently supports only MMIO-backed MSCs and fails for firmware-backed interfaces. IDA helpers allocate/free CSU and MBWU monitor indices based on class capabilities. Function prototypes expose enable/disable, reset, config apply, monitor read/reset, topology lookup, and resctrl setup/teardown hooks.

The bottom half defines MPAM architecture v1 register offsets and bitfields. `mpam_devices.c` uses these definitions to read feature ID registers, select PARTIDs/RIS/monitors, configure CPBM/MBW/priority controls, inspect errors, and program monitor filters and counters.

## Dependencies

The header depends on `linux/arm_mpam.h`, Linux bitmap/list/mutex/spinlock/SRCU primitives, resctrl types, platform device declarations, and `asm/mpam.h` for architecture-specific MPAM task/static-key helpers.

## Integration Points

This file is included by both `mpam_devices.c` and `mpam_resctrl.c`. It also exposes no-op resctrl functions when `CONFIG_RESCTRL_FS` is disabled, allowing the device code to call resctrl hooks unconditionally.

## Risks

- Locking rules are embedded in comments and helper assertions; misuse of `part_sel_lock`, `cfg_lock`, SRCU, or `mon_sel_lock` can corrupt hardware programming or race teardown.
- `mpam_mon_sel_lock()` warns and fails for non-MMIO interfaces, while `mpam_devices.c` currently rejects PCC-backed MSCs; future firmware-backed support must update both places.
- KUnit packing of `struct mpam_props` changes layout under test configuration, so code must avoid assumptions that only hold for the unpacked production layout.
- Register bit definitions are broad and central; incorrect masks affect all feature discovery and programming paths.

## Test/Build Signals

Build signals include successful inclusion with and without `CONFIG_RESCTRL_FS`, and with `CONFIG_MPAM_KUNIT_TEST` packing enabled. Runtime validation is indirect through MSC probe, monitor allocation, resctrl resource exposure, and absence of lockdep warnings in paths using the declared locks and helpers.
