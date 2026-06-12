# Research: sources/linux/drivers/gpu/drm/radeon/rv770_smc.c

## Purpose

`rv770_smc.c` implements low-level host-side control of the Radeon SMC for RV770-class and related ASIC families. It clears and writes SMC SRAM, loads SMC firmware bytes, programs interrupt vectors, starts and resets the SMC, toggles the SMC clock, sends host messages, waits for inactive state, and exposes dword read/write helpers for SMC SRAM. The file is hardware-facing and uses register access macros to manipulate SMC registers defined in `rv770d.h`.

## Important APIs and Data Structures

The file provides the public functions declared in `rv770_smc.h`: `rv770_copy_bytes_to_smc`, `rv770_start_smc`, `rv770_reset_smc`, `rv770_stop_smc_clock`, `rv770_start_smc_clock`, `rv770_is_smc_running`, `rv770_send_msg_to_smc`, `rv770_wait_for_smc_inactive`, `rv770_load_smc_ucode`, `rv770_read_smc_sram_dword`, and `rv770_write_smc_sram_dword`.

Internal helpers are `rv770_set_smc_sram_address`, `rv770_program_interrupt_vectors`, and `rv770_clear_smc_sram`. The interrupt-vector data arrays are static per-family byte tables for RV770, RV730, RV710, RV740, Cedar, Redwood, Juniper, Cypress/Hemlock, Barts, Turks, Caicos, and Cayman.

The implementation uses `struct radeon_device` fields directly: `rdev->smc_idx_lock` serializes indexed SRAM access, `rdev->smc_fw` supplies firmware bytes, `rdev->family` selects firmware offsets and interrupt-vector tables, and `rdev->usec_timeout` bounds polling loops.

## Control Flow

SMC SRAM addressing starts in `rv770_set_smc_sram_address`. It rejects unaligned addresses and addresses beyond a caller-provided limit, then writes `SMC_SRAM_ADDR` with auto-increment disabled.

`rv770_copy_bytes_to_smc` validates 4-byte alignment of the start address and total length against the limit, locks `smc_idx_lock`, writes full dwords in SMC big-endian byte order through `SMC_SRAM_DATA`, and handles trailing bytes with a read-modify-write that preserves the untouched low-order bytes of the final dword.

`rv770_program_interrupt_vectors` requires a 4-byte multiple. If the requested SMC vector start is before `FIRST_SMC_INT_VECT_REG`, it skips bytes until `FIRST_SMC_INT_VECT_REG`; then it writes big-endian dwords to the host interrupt-vector register window beginning at `SMC_ISR_FFD8_FFDB`.

`rv770_load_smc_ucode` first requires `rdev->smc_fw`, clears SRAM up to the supplied limit, selects firmware start, firmware size, interrupt-vector start, and interrupt-vector size by `rdev->family`, copies firmware data into SMC SRAM, and programs the interrupt vectors. Unknown ASIC families emit `DRM_ERROR` and call `BUG()`.

SMC lifecycle helpers directly manipulate `SMC_IO`: start sets `SMC_RST_N`, reset clears it, stop clock clears `SMC_CLK_EN`, and start clock sets `SMC_CLK_EN`. `rv770_is_smc_running` reports true only when both reset-not and clock-enable bits are set.

`rv770_send_msg_to_smc` checks that the SMC is running, writes a `PPSMC_Msg` into `HOST_SMC_MSG`, polls `HOST_SMC_RESP` for a nonzero result up to `usec_timeout`, then returns the response as `PPSMC_Result`. `rv770_wait_for_smc_inactive` polls `SMC_STOP_MODE` while the SMC is running, but it always returns `PPSMC_Result_OK` even if the timeout expires.

The dword read/write helpers lock `smc_idx_lock`, set the SRAM address with bounds validation, then read or write `SMC_SRAM_DATA`.

## Dependencies

The file includes `linux/firmware.h`, `radeon.h`, `rv770d.h`, `rv770_dpm.h`, `rv770_smc.h`, `atom.h`, and `radeon_ucode.h`. Register names and bit masks such as `SMC_SRAM_ADDR`, `SMC_SRAM_DATA`, `SMC_IO`, `SMC_RST_N`, `SMC_CLK_EN`, `SMC_STOP_MODE`, `SMC_MSG`, `HOST_SMC_MSG_MASK`, and `SMC_ISR_FFD8_FFDB` come from `rv770d.h`. Firmware offsets and sizes such as `RV770_SMC_UCODE_START` and `CAYMAN_SMC_INT_VECTOR_SIZE` come from `radeon_ucode.h`.

The code relies on kernel primitives and driver macros: `spin_lock_irqsave`, `spin_unlock_irqrestore`, `udelay`, `WREG32`, `RREG32`, `WREG32_P`, `DRM_ERROR`, and `BUG`.

## Integration Points

This file is the SMC service layer used by the DPM code described by `rv770_dpm.h` and by callers that need SMC SRAM access or SMC message delivery. Firmware loading integrates with the Radeon firmware object stored in `rdev->smc_fw`; family selection integrates with the Radeon ASIC family enumeration in `rdev->family`.

The register-level interface integrates with hardware through the memory-mapped Radeon register access macros. The SMC protocol integration uses `PPSMC_Msg` and `PPSMC_Result` from the SMC message definitions included via `rv770_smc.h` and `ppsmc.h`.

## Risks

Addressing is tightly constrained. Most SRAM operations require 4-byte aligned addresses and a correct `limit`; callers supplying a wrong limit can reject valid writes or permit writes beyond the intended SMC memory region. The firmware-copy path assumes the firmware blob has at least the family-specific `ucode_size`; there is no local length check against the firmware object's data size in this file.

Endianness handling is manual. Firmware and vector bytes are packed into big-endian dwords before register writes, while read/write dword helpers pass raw 32-bit values. Mixing byte-copy and dword APIs without accounting for SMC byte order can produce confusing results.

Timeout handling is uneven. `rv770_send_msg_to_smc` returns the final response value, which may remain zero after timeout. `rv770_wait_for_smc_inactive` does not report timeout failure and always returns OK if the SMC was running. Unknown family handling calls `BUG()`, so an unsupported family is fatal.

Concurrency is protected only around indexed SRAM address/data access. Other SMC control registers and message registers are not locally serialized, so higher-level DPM sequencing must prevent conflicting lifecycle or message operations.

## Test and Build Signals

Build signals include successful compilation with all family firmware offset macros available and matching function prototypes from `rv770_smc.h`. Warnings around pointer casts, enum conversions, or missing family constants would indicate integration drift.

Runtime signals include successful SMC firmware upload for every supported family switch case, correct SRAM clear and byte-copy behavior for aligned and trailing-byte writes, successful interrupt-vector programming, correct `rv770_is_smc_running` state after clock/reset operations, valid responses from `rv770_send_msg_to_smc`, and stable DPM transitions that depend on SMC firmware. Fault-path tests should cover null firmware, unaligned SRAM addresses, writes beyond limits, interrupt-vector sizes not divisible by four, and unsupported family handling.
