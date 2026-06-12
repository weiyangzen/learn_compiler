# Research: sources/linux/drivers/gpu/drm/radeon/ci_smc.c

## Purpose
Provides the low-level CI SMC access layer used by the DPM backend. It loads SMC firmware into SMC SRAM, copies arbitrary byte ranges into SRAM, reads and writes 32-bit SMC SRAM words, controls SMC reset/clock state, programs the startup jump instruction, and checks whether the SMC processor is running.

## Important APIs/data structures
The internal helper `ci_set_smc_sram_address()` validates 4-byte alignment and address limit before programming `SMC_IND_INDEX_0` and disabling auto-increment. Exported helpers include `ci_copy_bytes_to_smc()`, `ci_start_smc()`, `ci_reset_smc()`, `ci_program_jump_on_start()`, `ci_stop_smc_clock()`, `ci_start_smc_clock()`, `ci_is_smc_running()`, `ci_load_smc_ucode()`, `ci_read_smc_sram_dword()`, and `ci_write_smc_sram_dword()`. Firmware loading handles both `rdev->new_fw` with `struct smc_firmware_header_v1_0` and legacy family-specific firmware sizes/addresses for Bonaire and Hawaii.

## Control flow
SRAM access begins with alignment and limit checks. Byte copying locks `rdev->smc_idx_lock`, writes full 32-bit big-endian words through `SMC_IND_DATA_0`, and performs a read-modify-write for trailing bytes so partial final words preserve existing low-order data. Firmware loading validates that `rdev->smc_fw` exists, derives the start address, size, and source pointer from either the new firmware header or legacy family constants, rejects unaligned firmware sizes, enables SMC indirect auto-increment, streams big-endian 32-bit words into SRAM, disables auto-increment, and unlocks. Start/stop helpers manipulate SMC reset and clock-control bits, while `ci_is_smc_running()` checks that the clock is not disabled and the SMC program counter has reached the expected firmware region.

## Dependencies
The file depends on Linux firmware support, Radeon device state and register access macros from `radeon.h`, CI register definitions from `cikd.h`, PPSMC definitions, SMC firmware header definitions from `radeon_ucode.h`, and CI DPM declarations from `ci_dpm.h`. It relies on `rdev->smc_fw`, `rdev->new_fw`, `rdev->family`, `rdev->smc_idx_lock`, and register macros such as `WREG32`, `RREG32`, `WREG32_SMC`, and `RREG32_SMC`.

## Integration points
`ci_dpm.c` calls these helpers during firmware upload, SMC startup/shutdown, firmware header parsing, DPM table upload, fan table upload, MC register table upload, soft-register writes, and memory timing updates. The helpers are the boundary between host driver structures and SMC-visible SRAM. `ci_load_smc_ucode()` integrates with firmware blobs and legacy per-family firmware constants, while `ci_program_jump_on_start()` prepares address zero so the SMC starts at the uploaded firmware entry.

## Risks
All SRAM operations are sensitive to alignment and `limit`; incorrect offsets or sizes fail with `-EINVAL` or can corrupt SMC-visible data if a caller passes a wrong but in-range location. The SMC address space is big-endian, so byte packing must remain consistent with firmware table expectations. `ci_program_jump_on_start()` passes a very small limit tied to the jump data size, so it is intentionally narrow and should not be generalized casually. Legacy firmware loading calls `BUG()` for an unknown ASIC family, making family dispatch correctness critical. `ci_is_smc_running()` uses a program-counter threshold heuristic and may not distinguish all failure modes.

## Test/build signals
Build success requires firmware header types, legacy SMC firmware address/size constants, SMC register macros, and Radeon firmware fields. Runtime signals include `ci_load_smc_ucode()` returning zero, SMC start causing `ci_is_smc_running()` to become true after DPM startup, SMC table reads returning valid firmware header offsets, and no `-EINVAL` from SRAM alignment/limit checks during DPM table, fan table, or MC table upload.
