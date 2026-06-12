# Research: sources/linux/drivers/accel/amdxdna/npu6_regs.c

## Purpose
- Defines the AMD XDNA device descriptor for the NPU6 revision, again using the common NPU4-style register layout and capability tables.

## Important APIs/Data Structures
- Static config object: `npu6_dev_priv`.
- Exported descriptor: `dev_npu6_info`.
- BAR and register constants describe the same public register, mailbox SRAM, PSP, and SMU apertures expected by the shared AIE2 backend.

## Control Flow
- Declarative only. The PCI layer matches this descriptor for device `0x17f0` revision `0x20`, then standard AIE2 init and query paths use it unchanged.

## Dependencies
- Reuses the NPU4 runtime-config, DPM, and firmware-feature tables and depends on `aie2_pci.h` definitions.

## Integration Points
- Provides another revision entry for the common AMD XDNA PCI and AIE2 code paths without introducing a new backend implementation.

## Risks
- The firmware path here points to `17f0_10`, so correctness depends on NPU6 intentionally sharing the NPU4 firmware image layout.
- Any divergence between NPU6 hardware and the reused NPU4 tables would surface as runtime MMIO or capability mismatches.

## Test/Build Signals
- Build signals: `dev_npu6_info` resolves into the revision table and links against reused NPU4 symbols.
- Runtime signals: successful start on revision `0x20` with the shared firmware path and DPM behavior.
