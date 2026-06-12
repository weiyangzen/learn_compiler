# Research: sources/linux/drivers/accel/amdxdna/amdxdna_pci_drv.h

## Purpose
- Defines the generic AMD XDNA device, client, backend-ops, and logging interfaces shared across the PCI driver, GEM, context, PM, and AIE2 backend code.

## Important APIs/Data Structures
- Logging and helper macros: `XDNA_INFO`, `XDNA_WARN`, `XDNA_ERR`, `XDNA_DBG`, `XDNA_MBZ_DBG`, `to_xdna_dev()`.
- Backend contract: `struct amdxdna_dev_ops`, `struct amdxdna_dev_info`, `struct amdxdna_device_id`.
- Runtime state: `struct amdxdna_dev`, `struct amdxdna_client`, `struct amdxdna_fw_ver`.
- Addressing helpers: `amdxdna_iova_on()` and `amdxdna_pasid_on()`.
- External declarations for sysfs, IOMMU, and register-table device descriptors.

## Control Flow
- The header is declarative but central: its ops table defines how the generic PCI shell calls backend init, fini, suspend, resume, hardware-context, command-submit, info-query, and HMM invalidation hooks.

## Dependencies
- Included throughout the AMD XDNA directory.
- Depends on DRM, PCI, and Linux synchronization primitives indirectly via the structure fields it exposes.

## Integration Points
- This header is the stable handshake between `amdxdna_pci_drv.c` and the AIE2 backend in `aie2_pci.c`.
- It also binds memory and context subsystems to shared client and device state.

## Risks
- Ops-table drift is high-impact because almost every AMD XDNA translation unit depends on it.
- The `struct amdxdna_client` lifetime rules are subtle: fields like `sva`, `mm`, `hwctx_srcu`, and `dev_heap` must stay coherent across open, submit, close, and remove paths.

## Test/Build Signals
- Build signals: all AMD XDNA translation units agree on struct layout and backend method signatures.
- Runtime signals: proper cross-subsystem behavior when clients open, submit work, map BOs, and suspend or resume devices.
