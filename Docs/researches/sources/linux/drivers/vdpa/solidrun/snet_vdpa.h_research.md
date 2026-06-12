# Research: sources/linux/drivers/vdpa/solidrun/snet_vdpa.h

## Purpose
This header defines the shared state, DPU config structures, accessors, logging macros, and cross-file function declarations for the SolidRun SNET vDPA driver.

## Important APIs/Data Structures
Important structures are `snet_vq`, `snet`, `snet_dev_cfg`, `snet_cfg`, and `psnet`. Macros include SNET logging wrappers, `SNET_HAS_FEATURE`, `SNET_CFG_VER`, and config flags `SNET_CFG_FLAG_HWMON` and `SNET_CFG_FLAG_IRQ_PF`. Inline accessors read/write 32-bit and 64-bit values from mapped PF/VF BARs.

## Control Flow
The header has no standalone runtime flow. Its fields are populated by PF config discovery in `snet_main.c`, used by VF probe and vDPA callbacks, and consumed by `snet_ctrl.c` and `snet_hwmon.c` to locate control and monitor regions.

## Dependencies
It includes vDPA and PCI kernel headers and assumes virtio feature constants are visible through users. Optional `psnet_create_hwmon` declaration is guarded by `CONFIG_HWMON`.

## Integration Points
This header is the local ABI between SNET main driver logic, control-plane protocol code, and hwmon support. The packed config structures encode the DPU-to-host BAR contract.

## Risks
The packed BAR-backed config layout must remain synchronized with firmware. BAR accessors assume little-endian low-word-first 64-bit values. Shared structures contain both PF and VF state, so lifetime relationships between `psnet` and `snet` are important during SR-IOV teardown.

## Test/Build Signals
Compile success verifies cross-file agreement on structures and prototypes. Runtime validation comes from successful config parsing, SNET version negotiation, VQ creation, control commands, and optional hwmon registration.
