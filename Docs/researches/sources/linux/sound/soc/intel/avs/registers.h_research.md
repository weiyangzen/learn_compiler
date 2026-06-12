# Research: sources/linux/sound/soc/intel/avs/registers.h

## Purpose
`registers.h` centralizes AVS HD-audio/ADSP/ACE register offsets, bit masks, SRAM window layout, and typed MMIO helper macros. It is the low-level register contract used by platform DSP control, IPC interrupt handling, firmware windows, and polling code.

## Important APIs/data structures
- Defines PCI/HDA power and clock gate offsets such as `AZX_PCIREG_PGCTL`, `AZX_PCIREG_CGCTL`, and related masks.
- Defines generic ADSP core-control/status registers and masks such as `AVS_ADSP_REG_ADSPCS`, `AVS_ADSPCS_*`, and `AVS_MAIN_CORE_MASK`.
- Defines SKL, CNL, and MTL HIPC/HfIPC register offsets and busy/done masks.
- Defines MTL/LNL flag, interrupt, clock, and power-control register offsets used by newer platforms.
- Defines SRAM base offsets/window sizes for SKL, APL, and MTL plus logical windows for firmware regs, uplink, downlink, and debug.
- Provides `snd_hdac_adsp_read*`, `write*`, `update*`, and `read*_poll` macros over `adev->dsp_ba`.

## Control flow
- The header itself has no runtime control flow.
- Platform code uses the helper macros to read/modify/write registers and poll for conditions during power, reset, stall, IPC, and debug flows.
- SRAM address macros map logical firmware windows to actual MMIO addresses using `adev->spec->sram`.

## Dependencies
- Includes `<linux/io-64-nonatomic-lo-hi.h>`, `<linux/iopoll.h>`, and `<linux/sizes.h>`.
- Assumes `struct avs_dev` has `dsp_ba`, `base.core`, and `spec->sram`/`spec->hipc` fields.
- Depends on HD-audio register helper functions/macros from the ALSA HDA core.

## Integration points
- Used by `mtl.c`, `ptl.c`, `skl.c`, and other platform files for DSP core and IPC register access.
- Firmware log/coredump code uses SRAM address/window helpers.
- IPC transport code uses HIPC/HfIPC offsets and masks from platform specs plus these constants.

## Risks
- Register offsets are platform-specific; using the wrong offset family can hang power transitions or lose IPCs.
- Update macros perform read-modify-write without explicit locking; callers must provide any needed serialization.
- Poll macros dereference MMIO directly; invalid mappings or powered-down devices can return sentinel values that callers must handle.
- SRAM window calculations depend on correct platform `spec` data.

## Test/build signals
- Compile coverage catches missing fields/macros but not wrong numeric offsets.
- Hardware boot, firmware IPC, log dumping, and coredump tests provide practical validation of register definitions.
- Power-management stress tests are important because most offsets are exercised during suspend/resume and D0ix transitions.
