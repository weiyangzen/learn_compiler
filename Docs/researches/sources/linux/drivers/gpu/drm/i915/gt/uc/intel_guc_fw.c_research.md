# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.c

## Purpose
`intel_guc_fw.c` uploads GuC firmware to hardware. It programs required GuC/GT registers, transfers RSA authentication data, launches the uCode DMA upload, polls GuC boot status, and records firmware running or load-failed status.

## Important APIs/Data Structures
The exported function is `intel_guc_fw_upload()`. Internal helpers include `guc_prepare_xfer()`, `guc_xfer_rsa_mmio()`, `guc_xfer_rsa_vma()`, `guc_xfer_rsa()`, `guc_load_done()`, and `guc_wait_ucode()`. It uses `struct intel_guc`, `struct intel_uc_fw`, `struct intel_gt`, and `struct intel_uncore`.

## Control Flow
Upload first programs `GUC_SHIM_CONTROL`, doorbell enable registers, Gen9 clock/RC6 related registers, and newer debug register mirroring. RSA data is copied either through UOS scratch registers or a GGTT-pinned VMA depending on firmware metadata. The firmware image is uploaded at offset `0x2000` with `UOS_MOVE`. `guc_wait_ucode()` polls `GUC_STATUS`, recognizes ready, BootROM failures, and uKernel failures, maps known errors to errno values, logs timing/frequency data, and marks the firmware status.

## Dependencies
The file depends on GuC MMIO register definitions, uncore register access, RPS frequency helpers, UC firmware upload/copy/status helpers, wait utilities, and GuC print macros.

## Integration Points
`intel_guc_fw_upload()` is called during UC hardware init, resume, and GPU reset reload flows. Its success enables later GuC CT, submission, logging, SLPC, and RC setup.

## Risks
Firmware load is sensitive to GT frequency, thermal throttling, platform-specific BootROM expectations, RSA transfer mode, and exact shim register programming. Status decode must stay synchronized with firmware/BootROM error codes. Timeouts are longer in debug builds and may mask slow-load issues differently from production builds.

## Test/Build Signals
Build validation covers register macros and UC firmware helper prototypes. Runtime signals include GuC load status transitions, detailed failure logs for BootROM/uKernel status, excessive-init-time warnings, and final `INTEL_UC_FIRMWARE_RUNNING` or `INTEL_UC_FIRMWARE_LOAD_FAIL` state.
