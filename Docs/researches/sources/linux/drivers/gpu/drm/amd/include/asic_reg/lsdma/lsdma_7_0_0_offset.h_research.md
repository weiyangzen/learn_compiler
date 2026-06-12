# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_offset.h

## Purpose

This header is the LSDMA 7.0.0 register offset map for AMDGPU ASIC register programming. It defines symbolic `regLSDMA_*` macros for the `lsdma0_lsdma0dec` address block, with the same documented base address comment of `0x45000` used by the nearby 6.0.0 map.

The file is generated-style register metadata rather than executable code. It lets LSDMA 7.0.0 consumers refer to hardware registers by symbolic names and pair each offset with a `_BASE_IDX` macro.

## Important APIs and Data Structures

There are no functions, structs, or runtime objects. The macro namespace is the exported interface:

- `regLSDMA_UCODE_*`, `regLSDMA_ERROR_INJECT_*`, `regLSDMA_ECC_CNTL`, `regLSDMA_ERROR_LOG`, `regLSDMA_EDC_COUNTER*`, and performance-counter registers cover firmware, error, ECC, and diagnostics.
- `regLSDMA_STATUS_REG` through `regLSDMA_STATUS4_REG`, `regLSDMA_EXCEPTION_STATUS`, `regLSDMA_PIO_STATUS`, and `regLSDMA_PF_PIO_STATUS` provide status and exception register locations.
- `regLSDMA_DCC_CNTL` appears in this 7.0.0 map at offset `0x002d`, replacing the 6.0.0 `regLSDMA_VF_PIO_STATUS` use of that slot.
- `regLSDMA_PIO_SRC_ADDR_*`, `regLSDMA_PIO_DST_ADDR_*`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_CONSTFILL_DATA`, and `regLSDMA_PIO_CONTROL` define PIO transfer programming registers.
- `regLSDMA_QUEUE0_*` and `regLSDMA_QUEUE1_*` define ring-buffer, indirect-buffer, writeback polling, CSA, AQL, preemption, context, doorbell, watermark, dummy, and mid-command registers.
- `regLSDMA_UTCL1_*`, `regLSDMA_PHYSICAL_ADDR_*`, `regLSDMA_ATOMIC_*`, and `regLSDMA_RELAX_ORDERING_LUT` expose translation, XNACK, physical-address, atomic, and ordering registers.

All visible `_BASE_IDX` macros in this file are `0`. The line `regLSDMA_GPU_IOV_VIOLATION_LOG_BASE_IDX` has a base index but no paired offset macro in the visible file, so consumers should not infer a usable register address from that macro alone.

## Control Flow

There is no executable control flow. The only compile-time control is the `_lsdma_7_0_0_OFFSET_HEADER` include guard.

The register order suggests hardware programming phases but does not implement them. Consumer code is responsible for sequencing global control, PIO setup, queue setup, doorbell updates, preemption, status polling, and recovery.

## Dependencies

This file has no `#include` dependency. It depends on AMDGPU register-access conventions and should be paired with the correct 7.0.0 field-layout definitions when bit manipulation is required.

It is closely related to the 6.0.0 LSDMA offset header but is not interchangeable. Shared register names can have different offsets between the two versions, and a small set of registers is version-specific.

## Integration Points

Driver code targeting LSDMA 7.0.0 includes this header to address the LSDMA block through AMDGPU MMIO helpers. Important integration points include:

- LSDMA queue creation and scheduling using `regLSDMA_QUEUE0_*` and `regLSDMA_QUEUE1_*`.
- Write-pointer polling integration using `regLSDMA_QUEUE{0,1}_RB_WPTR_POLL_ADDR_*`, which in 7.0.0 is located near the ring-buffer poll-control registers.
- PIO copy/fill programming using the PIO source, destination, command, const-fill, control, and status registers.
- Interrupt, clock, memory-power, and control code using `regLSDMA_INT_CNTL`, `regLSDMA_MEM_POWER_CTRL`, `regLSDMA_CLK_CTRL`, `regLSDMA_CNTL`, and `regLSDMA_CHICKEN_BITS`.
- Diagnostic and recovery code using status, exception, ECC, EDC, performance-counter, and UTCL1/XNACK registers.

Compared with 6.0.0, this map adds `regLSDMA_DCC_CNTL` and omits `regLSDMA_VF_PIO_STATUS`, `regLSDMA_GB_ADDR_CONFIG`, and `regLSDMA_GB_ADDR_CONFIG_READ`. It also relocates many PIO, queue-status, doorbell, CSA, AQL, preemption, and queue-control offsets.

## Risks

The largest risk is accidental cross-version use. Many shared symbols have moved from the 6.0.0 offsets. For example, 7.0.0 places `regLSDMA_PIO_SRC_ADDR_LO` at `0x0070` instead of `0x0069`, `regLSDMA_PIO_STATUS` at `0x007a` instead of `0x0032`, and queue management/status fields in more compact regions than 6.0.0. Using a 6.0.0 offset with 7.0.0 field logic, or the reverse, can read or write unrelated hardware state.

The header provides locations only. It does not describe field masks, access modes, reset values, ordering constraints, or side effects. Any direct writes to power, clock, DCC, error injection, ECC, or preemption registers need hardware-version-specific review.

The standalone `regLSDMA_GPU_IOV_VIOLATION_LOG_BASE_IDX` macro is suspicious because this file does not define a matching `regLSDMA_GPU_IOV_VIOLATION_LOG` offset. Consumers should not treat it as proof that the register is present in this map.

## Test and Build Signals

Validation is mostly through compile and hardware tests:

- Successful AMDGPU build for configurations selecting LSDMA 7.0.0 register headers.
- No macro redefinition conflicts when included with other generated ASIC headers.
- Register smoke tests on LSDMA 7.0.0 hardware covering queue initialization, command submission, doorbell handling, PIO copy/fill, status polling, and reset/recovery paths.
- Version-delta review ensuring no 6.0.0-only symbols such as `regLSDMA_VF_PIO_STATUS` or GB address config registers are referenced by 7.0.0 code.
- Diagnostics confirming relocated queue and PIO offsets are used consistently with the matching field masks for this hardware version.
