# Research: sources/linux/drivers/accel/amdxdna/npu5_regs.c

## Purpose
- Specializes the AMD XDNA device descriptor for the NPU5 revision while reusing the NPU4 runtime-config, DPM, and firmware-feature tables.

## Important APIs/Data Structures
- Static device-private config: `npu5_dev_priv`.
- Exported descriptor: `dev_npu5_info`.
- Register and BAR constants mirror the NPU4-style layout with a distinct firmware path and VBNV string.

## Control Flow
- Declarative only. Probe selects this descriptor for PCI device `0x17f0` revision `0x11`, and the generic AIE2 backend consumes the recorded offsets and firmware directory.

## Dependencies
- Reuses `npu4_default_rt_cfg`, `npu4_dpm_clk_table`, and `npu4_fw_feature_table`, so it depends on those cross-file symbols in addition to `aie2_pci.h`.

## Integration Points
- Keeps the generic backend unchanged while swapping only revision-specific constants and firmware pathing.

## Risks
- Cross-file reuse means an NPU4 table change can accidentally affect NPU5 behavior if the hardware revisions diverge later.
- The file is short, so subtle mistakes in the copied offsets or firmware path are easy to miss.

## Test/Build Signals
- Build signals: correct cross-file symbol resolution to the NPU4 tables and exported `dev_npu5_info`.
- Runtime signals: successful firmware load from `amdnpu/17f0_11/` and normal bring-up on revision `0x11`.
