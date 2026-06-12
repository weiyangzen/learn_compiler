# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.c

## Purpose
This file describes the DH895xCC physical-function hardware to the generic QAT core. It derives fuse-based masks and SKU data, exposes BAR and clock information, sets service and interrupt callbacks, and configures PF/VF messaging behavior.

## Important APIs / Data Structures
- `adf_init_hw_data_dh895xcc()` fills `struct adf_hw_device_data` with limits, callbacks, firmware names, and PF/VF ops.
- `get_accel_mask()`, `get_ae_mask()`, `get_accel_cap()`, and `get_sku()` convert fuse and legacy-fuse values into usable capability data.
- VF2PF interrupt helpers `enable_vf2pf_interrupts()`, `disable_all_vf2pf_interrupts()`, and `disable_pending_vf2pf_interrupts()` manage interrupt masking with hardware-specific workarounds.
- `configure_iov_threads()` delegates AE-to-function mapping setup for SR-IOV.

## Control Flow
At probe time, the PF driver allocates `adf_hw_device_data` and calls `adf_init_hw_data_dh895xcc()`. Later consumers use the populated function pointers to query masks, counts, BAR IDs, admin/arbiter operations, reset operations, and device configuration callbacks. Interrupt helper calls manipulate PMISC registers to safely mask or re-enable VF-originated interrupts while handling a documented race in the hardware.

## Dependencies
- Generic Gen2 QAT support libraries such as `adf_gen2_*`.
- Heartbeat support and PF/VF messaging infrastructure.
- Fuse and CSR definitions in `adf_dh895xcc_hw_data.h` and other QAT headers.

## Integration Points
- Central hardware-description input for the DH895xCC PF PCI driver.
- Supplies firmware names used by module metadata and firmware loading.
- Exposes PF/VF ops that other SR-IOV paths rely on.

## Risks
- Capability and mask calculation depends on exact fuse semantics; mistakes disable working hardware or enable unsupported slices.
- The VF interrupt masking workaround is subtle and race-aware; regressions can cause lost VF notifications.
- Many generic QAT subsystems assume these callback pointers are valid and internally consistent.

## Test / Build Signals
- Built into the DH895xCC PF object.
- Runtime signals include correct accelerator/AE counts, successful SR-IOV messaging, and proper firmware capability exposure.
- Useful coverage includes different SKU fuse combinations and VF interrupt handling under load.
