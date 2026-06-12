# Research: sources/linux/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.h

## Purpose
This header is the 6xxx/gen6 hardware contract. It defines BAR masks, fuse offsets, interrupt and admin CSR offsets, ring-reset and virtual-channel registers, watchdog offsets, anti-rollback registers, firmware names, RL constants, and the inline wireless-SKU classifier used by the 6xxx driver stack.

## Important APIs/Data Structures
Important data is the `ADF_GEN6_*` register map, `enum icp_qat_gen6_slice_mask`, the `ADF_6XXX_*` firmware-object names, RL constants, and `adf_6xxx_is_wcy()`.

## Control Flow
There is no direct control flow in the header, but almost every major 6xxx runtime path in the paired source uses these offsets and masks for PM, interrupt routing, service validation, VC setup, anti-rollback, and RL.

## Dependencies
It depends on `adf_accel_devices.h`, `adf_cfg_common.h`, and `adf_dc.h` because the constants span raw hardware, service layout, and compression concerns.

## Integration Points
It is the compile-time foundation for the 6xxx probe file and the 6xxx hw-data source. The wireless-SKU inline helper is used to choose both probe defaults and later capability/firmware behavior.

## Risks
The risk is breadth: one stale constant can break a distant subsystem such as PM, VC programming, or secure-version checking. The single-bit wireless-SKU inference is especially high leverage.

## Test/Build Signals
Signals are successful build inclusion and later correct CSR use by the 6xxx runtime. There are no tests in the header.
