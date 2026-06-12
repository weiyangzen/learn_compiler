# Research: sources/linux/drivers/accel/amdxdna/npu1_regs.c

## Purpose
- Encodes the register-map, firmware path, DPM table, feature table, and device descriptor for the NPU1 variant of the AMD XDNA AIE2 backend.

## Important APIs/Data Structures
- Static configuration tables: `npu1_default_rt_cfg`, `npu1_dpm_clk_table`, `npu1_fw_feature_table`, `npu1_dev_priv`.
- Exported device descriptor: `dev_npu1_info`.
- Register and BAR constants define mailbox, PSP, SMU, and SRAM apertures for this device revision.

## Control Flow
- This file is declarative: probe code in `amdxdna_pci_drv.c` matches the PCI revision to `dev_npu1_info`, and later AIE2 startup code consumes the offsets and firmware path defined here.

## Dependencies
- Depends on `aie2_pci.h` for config and offset macros and on `amdxdna_pci_drv.h` for the exported device-info type.

## Integration Points
- Supplies the per-revision `amdxdna_dev_info` consumed by the generic PCI driver and the AIE2 backend.
- Chooses `npu1_set_dpm` as the hardware DPM callback and advertises firmware feature availability for protocol matching.

## Risks
- Every address constant is hardware-specific; a bad BAR association or offset silently breaks MMIO.
- Firmware compatibility is expressed through the feature table, so incorrect version ranges could enable unsupported protocol features.

## Test/Build Signals
- Build signals: the exported `dev_npu1_info` links into the device-id table.
- Runtime signals: successful probe on PCI device `0x1502` revision `0x0`, correct firmware load path, and working mailbox or SMU bring-up.
