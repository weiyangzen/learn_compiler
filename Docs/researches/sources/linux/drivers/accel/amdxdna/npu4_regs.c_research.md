# Research: sources/linux/drivers/accel/amdxdna/npu4_regs.c

## Purpose
- Defines the register apertures, runtime-config defaults, DPM table, firmware feature matrix, and device descriptor for the NPU4 AMD XDNA variant.

## Important APIs/Data Structures
- Configuration objects: `npu4_default_rt_cfg`, `npu4_dpm_clk_table`, `npu4_fw_feature_table`, `npu4_dev_priv`.
- Exported descriptor: `dev_npu4_info`.
- Hardware constants cover public scratch registers, mailbox SRAM offsets, and PSP or SMU BAR layout.

## Control Flow
- Declarative only. The generic PCI layer selects this descriptor for device `0x17f0` revision `0x10`, after which AIE2 startup uses the offsets, feature table, and `npu4_set_dpm` callback recorded here.

## Dependencies
- Uses offset macros and feature enums from `aie2_pci.h`.

## Integration Points
- Provides the hardware-specific personality for NPU4 while reusing the common `aie2_ops` backend.
- Extends feature coverage to preemption, temporal-only mode, and app-health support based on firmware version ranges.

## Risks
- The runtime-config table encodes feature-gated settings like frame-boundary preemption; mismatched firmware version predicates could make bring-up fail or misconfigure behavior.
- Reusing the common backend increases the importance of this file accurately describing all register differences.

## Test/Build Signals
- Build signals: `dev_npu4_info` resolves from the device-id table and shares symbols like `npu4_default_rt_cfg` with sibling variant files.
- Runtime signals: successful probe on revision `0x10`, valid preemption capability exposure, and correct DPM scaling.
