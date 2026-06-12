# Research: sources/linux/drivers/gpu/drm/radeon/si_smc.c

## Purpose

`si_smc.c` provides low-level Southern Islands SMC firmware access for the Radeon driver. It loads SMC microcode, controls SMC reset and clock state, writes and reads SMC SRAM through indirect registers, and sends mailbox messages to the SMC. Higher-level DPM code in `si_dpm.c` uses these helpers to upload SMC tables and coordinate power-management state transitions.

The file is deliberately hardware-facing and small: it does not decide power policy. It supplies the transport layer for SMC memory and message operations.

## Important APIs/data structures

- `si_copy_bytes_to_smc()` copies an arbitrary byte buffer into SMC SRAM, enforcing 4-byte start alignment and a caller-provided SRAM limit. It handles SMC big-endian word layout and read-modify-write for trailing partial words.
- `si_start_smc()`, `si_reset_smc()`, `si_stop_smc_clock()`, and `si_start_smc_clock()` manipulate SMC reset and clock control registers.
- `si_program_jump_on_start()` writes the initial jump instruction at SMC address zero before startup.
- `si_is_smc_running()` checks reset and clock disable bits.
- `si_send_msg_to_smc()` writes a `PPSMC_Msg` into `SMC_MESSAGE_0` and polls `SMC_RESP_0` for a `PPSMC_Result`.
- `si_wait_for_smc_inactive()` polls SMC clock-control state until the SMC is inactive, returning OK even if the SMC was already stopped.
- `si_load_smc_ucode()` loads SMC firmware from either the newer firmware header format or legacy family-specific fixed offsets/sizes.
- `si_read_smc_sram_dword()` and `si_write_smc_sram_dword()` read or write one SMC SRAM dword through the indirect access window.
- The private helper `si_set_smc_sram_address()` validates alignment/bounds and programs `SMC_IND_INDEX_0` plus `SMC_IND_ACCESS_CNTL`.

Data structure dependencies are mostly firmware headers (`struct smc_firmware_header_v1_0`) and Radeon device fields such as `rdev->smc_fw`, `rdev->new_fw`, `rdev->family`, `rdev->usec_timeout`, and `rdev->smc_idx_lock`.

## Control flow

All SRAM access starts by setting an indirect SMC SRAM address with `si_set_smc_sram_address()`. This helper rejects unaligned addresses and addresses whose final dword exceeds the supplied limit, writes the index register, and disables auto-increment unless a caller explicitly enables it.

`si_copy_bytes_to_smc()` validates the byte range, locks `rdev->smc_idx_lock`, writes full 4-byte words in SMC big-endian order, and handles any final 1-3 bytes by reading the original dword, replacing only the high-order bytes covered by the source buffer, and writing the merged word back. It unlocks on both success and error.

`si_load_smc_ucode()` validates that firmware is present, chooses the firmware start address and byte count, then streams 4-byte big-endian words into `SMC_IND_DATA_0` with auto-increment enabled. For new firmware it reads the common SMC firmware header and uses header offsets; for legacy firmware it switches on `CHIP_TAHITI`, `CHIP_PITCAIRN`, `CHIP_VERDE`, `CHIP_OLAND`, and `CHIP_HAINAN`. Firmware sizes must be dword-aligned.

SMC control flow during DPM enable normally resets and stops the SMC clock, loads firmware, programs the jump instruction, releases reset, starts the SMC clock, then uses mailbox messages for state transitions. `si_send_msg_to_smc()` refuses to send if `si_is_smc_running()` reports false, then polls for up to `rdev->usec_timeout` microseconds.

## Dependencies

The file includes Linux firmware support plus Radeon headers: `radeon.h`, `sid.h`, `ppsmc.h`, `radeon_ucode.h`, and `sislands_smc.h`. Register names and bit fields such as `SMC_IND_INDEX_0`, `SMC_IND_ACCESS_CNTL`, `AUTO_INCREMENT_IND_0`, `SMC_IND_DATA_0`, `SMC_SYSCON_RESET_CNTL`, `SMC_SYSCON_CLOCK_CNTL_0`, `RST_REG`, `CK_DISABLE`, `CKEN`, `SMC_MESSAGE_0`, and `SMC_RESP_0` come from SI register/SMC headers.

Firmware-family constants such as `TAHITI_SMC_UCODE_START`, `PITCAIRN_SMC_UCODE_SIZE`, and related chip entries come from the SMC firmware headers. The new-firmware path depends on `radeon_ucode_print_smc_hdr()` and little-endian header fields.

Concurrency depends on `rdev->smc_idx_lock`; all indirect SRAM read/write paths take this lock because the SMC indirect address and data registers are shared mutable hardware state.

## Integration points

`si_dpm.c` is the main caller. It uses `si_load_smc_ucode()` during DPM enable, `si_read_smc_sram_dword()` to discover SMC table offsets from the firmware header, `si_copy_bytes_to_smc()` to upload state, CAC, DTE, SPLL, MC, fan, and PAPM tables, and `si_send_msg_to_smc()` for all SMC state-control commands.

The Radeon firmware loading path must populate `rdev->smc_fw` before this file can load microcode. The ASIC family stored in `rdev->family` must match the firmware blob when using the legacy layout. Runtime timeout behavior integrates with `rdev->usec_timeout`.

## Risks

SMC SRAM is big-endian while the host driver runs on little-endian systems, so byte ordering in firmware and table writes is critical. `si_copy_bytes_to_smc()` explicitly packs bytes into big-endian words; callers that pass already-converted SMC structures must still respect this SRAM word order.

All SRAM range checks depend on the caller's `limit`. A wrong limit can reject valid writes or fail to catch an invalid upload. Start addresses must be dword-aligned; partial trailing writes are supported, but partial leading writes are not.

The indirect SMC index/data registers are global hardware state. Missing lock coverage or bypassing these helpers could race with another SMC SRAM operation. Mailbox sends depend on SMC running state and a nonzero response; a firmware hang or unexpected response value will propagate as a failed `PPSMC_Result`.

The legacy firmware path calls `BUG()` on an unknown ASIC family, which is severe. The new-firmware path trusts header offsets and sizes after basic presence/alignment checks, so firmware/header mismatch is high risk.

## Test/build signals

Compile-time signals include successful linkage with SI register definitions, SMC firmware constants, `PPSMC_Msg`/`PPSMC_Result` enums, and Radeon firmware-header structures.

Runtime success is visible when SMC firmware loads without `-EINVAL`, `si_process_firmware_header()` in `si_dpm.c` can read valid table offsets, mailbox commands return `PPSMC_Result_OK`, and DPM enable proceeds past SMC startup. Failure signals include missing `rdev->smc_fw`, unaligned firmware sizes, unknown legacy ASIC family, timeout waiting for `SMC_RESP_0`, and invalid SRAM ranges returned by read/write helpers.
