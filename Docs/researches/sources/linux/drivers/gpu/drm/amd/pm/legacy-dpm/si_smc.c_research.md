# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c

## Purpose

`si_smc.c` implements low-level Southern Islands SMC access helpers. It writes firmware and tables into SMC SRAM, starts/resets/clocks the SMC microcontroller, sends SMC messages, and exposes dword read/write helpers used by legacy DPM code.

## Important APIs/data structures

- `amdgpu_si_copy_bytes_to_smc()` copies arbitrary byte ranges into SMC SRAM, preserving big-endian SMC word layout and doing read-modify-write for trailing bytes.
- `amdgpu_si_load_smc_ucode()` parses `smc_firmware_header_v1_0` from `adev->pm.fw`, records firmware version, and streams aligned firmware words into SMC SRAM.
- `amdgpu_si_start_smc()`, `amdgpu_si_reset_smc()`, `amdgpu_si_smc_clock()`, and `amdgpu_si_is_smc_running()` control or inspect SMC reset/clock state.
- `amdgpu_si_send_msg_to_smc()` writes `PPSMC_Msg` values and polls `mmSMC_RESP_0` for a `PPSMC_Result`.
- `amdgpu_si_read_smc_sram_dword()` and `amdgpu_si_write_smc_sram_dword()` expose synchronized dword SRAM access.

## Control flow

The private `si_set_smc_sram_address()` validates four-byte alignment and limit bounds, writes the indirect SRAM index, and disables auto-increment for direct access. Copy and dword helpers take `adev->reg.smc.lock` with IRQ save/restore before touching `mmSMC_IND_*` registers. Firmware loading enables indirect auto-increment, writes big-endian words until the firmware byte count is exhausted, then disables auto-increment. Message sending first verifies the SMC is running, chooses a longer timeout for slow state-transition messages, writes the message register, polls for a nonzero response, and emits a warning on timeout.

## Dependencies

The file depends on AMDGPU register access macros (`RREG32`, `WREG32`, `RREG32_SMC`, `WREG32_SMC`, `WREG32_P`), firmware parsing from `amdgpu_ucode.h`, SMC message definitions from `ppsmc.h`, SI register definitions from `sid.h`, and register lock state in `adev->reg.smc.lock`.

## Integration points

Legacy SI DPM uses these helpers to upload SMC firmware, write state tables defined in `sislands_smc.h`, update soft registers, and command firmware state transitions. The helper set is declared by `sislands_smc.h`, so table-building code can write SRAM without duplicating indirect register sequencing.

## Risks

SMC SRAM is big-endian while the host is generally little-endian, so any missed conversion corrupts firmware or table data. Limit and alignment checks prevent out-of-range writes; callers must pass the correct firmware/SRAM limit. `amdgpu_si_program_jump_on_start()` uses a limit derived from the tiny local jump sequence, so it is intentionally scoped to address zero rather than general SRAM. Message polling can block up to one second for selected messages and only warns on zero response before returning the raw result.

## Test/build signals

Build signals include successful compilation with SI register headers and firmware header definitions. Runtime signals include SMC firmware version logging, successful firmware upload, non-timeout responses to DPM messages, stable suspend/resume, and absence of SMC SRAM bounds or alignment errors during SI powerplay initialization.
