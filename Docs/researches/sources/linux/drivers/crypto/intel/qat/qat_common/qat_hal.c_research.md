# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_hal.c

## Purpose
This file is the QAT hardware-abstraction layer for acceleration-engine control. It drives AE CSRs, reset sequencing, context and local-memory modes, micro-instruction execution, register/xfer initialization, ustore writes, and chip bring-up needed by the firmware loader.

## Important APIs / Data Structures
- Core lifecycle entry points are `qat_hal_init()`, `qat_hal_deinit()`, `qat_hal_start()`, `qat_hal_reset()`, and `qat_hal_clr_reset()`.
- CSR helpers `qat_hal_rd_ae_csr()` and `qat_hal_wr_ae_csr()` implement retry-based indirect CSR access.
- Mode setters such as `qat_hal_set_ae_ctx_mode()`, `qat_hal_set_ae_nn_mode()`, `qat_hal_set_ae_lm_mode()`, and `qat_hal_set_ae_tindex_mode()` program AE execution modes.
- Microcode helpers like `qat_hal_exec_micro_inst()`, `qat_hal_wr_rel_reg()`, and `qat_hal_batch_wr_lm()` build and run tiny instruction sequences to touch otherwise hard-to-reach state.
- Ustore helpers `qat_hal_wr_uwords()` and related ECC/parity helpers serialize microcode into AE instruction memory.

## Control Flow
Initialization allocates and fills HAL state, derives chip-specific addressing and masks, then runs chip-init and reset-clear logic. Reset exit enables clocks, validates AE liveness, initializes default CSR state, optionally initializes eSRAM, waits for shared-RAM startup, and resets timestamps. Later, firmware-loader code calls mode setters and register initialization helpers; those frequently save context, inject micro-instructions into ustore, wait for execution, and then restore the original AE context and state. Start-up code also clears transfer registers and GPRs before enabling live contexts.

## Dependencies
- QAT loader and hardware headers such as `icp_qat_hal.h` and `icp_qat_uclo.h`.
- Device metadata from `adf_accel_devices.h` and `adf_common_drv.h`.
- PCI device IDs and chip-specific CSR information passed through `handle->chip_info`.

## Integration Points
- Serves as the execution backend for `qat_uclo.c` firmware-object parsing and image loading.
- Consumes chip-specific fields populated by device hardware-data code and firmware-loader handles.
- Interacts directly with CAP CSR space, AE CSRs, ustore, SRAM, and local-memory register maps.

## Risks
- This code is hardware-critical: bad CSR programming, wrong context restoration, or incorrect ECC generation can leave accelerators wedged.
- Many operations rely on bounded polling loops and timing assumptions; slow or misbehaving hardware turns those into init failures.
- The micro-instruction execution path temporarily overwrites live state, so restore bugs are high-impact and hard to diagnose.

## Test / Build Signals
- Built as foundational QAT firmware-loader support.
- Strong runtime signals include successful reset clear, AE liveness checks, no CSR timeout logs, and successful firmware loading afterward.
- Relevant validation includes cold-boot bring-up, repeated reset/restart cycles, and edge cases around 4-context versus 8-context mode.
