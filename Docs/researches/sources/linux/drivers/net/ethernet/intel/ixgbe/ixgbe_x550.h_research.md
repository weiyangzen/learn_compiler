# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.h

## Purpose
This header exposes the small public surface of the X550 support module to the rest of the `ixgbe` PF driver. It declares the X550EM_a media-value table and helper functions for firmware driver-version reporting, SR-IOV anti-spoofing controls, source-address pruning, and malicious-driver-detection handling.

## Important APIs/Data Structures
- `ixgbe_mvals_x550em_a` is an externally visible `IXGBE_MVALS_IDX_LIMIT` table used by the X550EM_a `ixgbe_info` descriptor.
- `ixgbe_set_fw_drv_ver_x550()` sends driver version data through firmware/manageability.
- `ixgbe_set_source_address_pruning_x550()` updates per-pool source pruning bits.
- `ixgbe_set_ethertype_anti_spoofing_x550()` updates per-VF ethertype anti-spoofing bits.
- `ixgbe_enable_mdd_x550()`, `ixgbe_disable_mdd_x550()`, `ixgbe_restore_mdd_vf_x550()`, and `ixgbe_handle_mdd_x550()` expose X550 malicious-driver-detection control and event handling.

## Control Flow
There is no runtime flow in the header itself. It is included by modules that need to call X550-specific helpers or refer to the X550EM_a media-value table. The functions are implemented in `ixgbe_x550.c` and normally reached through MAC operation-table hooks rather than direct ad hoc calls.

## Dependencies
- Includes `ixgbe_type.h` for `struct ixgbe_hw`, `IXGBE_MVALS_IDX_LIMIT`, and related hardware type definitions.
- Depends on callers already having initialized `struct ixgbe_hw` with the correct X550-family operation tables and register mappings.

## Integration Points
- SR-IOV and virtualization control code can use the anti-spoofing, pruning, and MDD helpers through `struct ixgbe_mac_operations`.
- Firmware/version reporting code uses `ixgbe_set_fw_drv_ver_x550()` through the MAC ops table.
- X550EM_a device descriptors use `ixgbe_mvals_x550em_a` when selecting per-device register/value metadata.

## Risks
- The prototypes expose low-level hardware helpers. Callers must pass valid VF indices, pool indices, and initialized hardware state; the header does not enforce those constraints.
- Because most functions are intended to be installed into operation tables, direct use outside the expected X550 context can write unsupported registers on non-X550 hardware.

## Test/Build Signals
- A normal `ixgbe` build that includes X550 support should catch prototype/implementation mismatches.
- Runtime confidence comes from probing X550EM_a devices, setting private virtualization controls, exercising MDD recovery, and confirming firmware driver-version commands complete without host-interface errors.
