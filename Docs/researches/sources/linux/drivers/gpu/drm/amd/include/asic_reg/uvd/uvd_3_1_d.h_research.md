# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_d.h

## Purpose

This UVD 3.1 register address header maps the AMD Unified Video Decoder hardware block to symbolic `mmUVD_*` and `ixUVD_*` constants. It lets AMDGPU video decode code configure semaphores, firmware/VCPU communication, memory-interface setup, clock/power gating, ring-buffer command submission, and status/timeout handling without hard-coded register offsets.

## Important APIs/Data Structures

The file defines preprocessor macros under `UVD_3_1_D_H`.

- Semaphore and GP/VCPU command registers: `mmUVD_SEMA_ADDR_LOW`, `mmUVD_SEMA_ADDR_HIGH`, `mmUVD_SEMA_CMD`, `mmUVD_GPCOM_VCPU_CMD`, and data registers.
- Decode address configuration: `mmUVD_UDEC_ADDR_CONFIG`, `mmUVD_UDEC_DB_ADDR_CONFIG`, and `mmUVD_UDEC_DBW_ADDR_CONFIG`.
- Context and clock-gating registers: `mmUVD_CTX_INDEX`, `mmUVD_CTX_DATA`, `mmUVD_CGC_GATE`, `mmUVD_CGC_STATUS`, `mmUVD_CGC_CTRL`, and indexed `ixUVD_CGC_*` controls.
- LMI and swap controls: `mmUVD_LMI_*`, `ixUVD_LMI_*`, and `ixUVD_MIF_*` address configuration registers.
- VCPU cache and engine control: `mmUVD_VCPU_CACHE_OFFSET0..2`, `mmUVD_VCPU_CACHE_SIZE0..2`, and `mmUVD_VCPU_CNTL`.
- Ring-buffer controller registers: `mmUVD_RBC_IB_*`, `mmUVD_RBC_RB_*`, and `mmUVD_RBC_IB_SIZE_UPDATE`.
- Power/status registers: `mmUVD_PGFSM_*`, `mmUVD_POWER_STATUS`, `mmUVD_STATUS`, and semaphore timeout controls.

## Control Flow

The header itself has no runtime flow. It supports an external initialization and submission flow: configure memory tiling/addressing, set up LMI and swap behavior, load or start firmware through VCPU registers, program ring and indirect-buffer addresses, enable interrupts/status handling, and poll status or timeout registers during command execution.

## Dependencies

There are no direct includes or local types. This address map depends on the matching `uvd_3_1_sh_mask.h` for bit fields and on AMDGPU register access helpers that know the difference between direct `mm` registers and indexed `ix` registers.

## Integration Points

The file integrates with AMDGPU UVD initialization, firmware boot, video decode command submission, power management, and reset/recovery paths. The ring-buffer controller registers connect kernel command queues to firmware processing, while LMI/MIF address configuration connects video surfaces and buffers to the GPU memory layout.

## Risks

UVD register programming is order-sensitive even though this header is not procedural. Using a wrong offset can break firmware boot, command submission, or memory addressing. Indexed `ixUVD_*` constants require the correct indirect access path. Generation differences are visible in nearby headers, especially cache-offset placement and later 64-bit BAR support, so sharing code across UVD versions must keep the selected address header aligned with the hardware.

## Test/Build Signals

Build coverage should confirm macro availability for UVD 3.1 code. Runtime signals include successful UVD firmware start, ring-buffer write/read pointer progress, decode job completion, semaphore behavior, clock/power-gating transitions, and clean recovery through soft reset/status paths.
