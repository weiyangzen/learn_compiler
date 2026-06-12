# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_aca.c

## Purpose

This file implements generic ACA error collection, logging, ECC accounting, and lifecycle management for rascore. It uses IP-version-specific ACA parsers to decode MCA bank data, updates per-block/socket/AID/XCD ECC counts, and notifies the platform about fatal, bad-page, and threshold events.

## Important APIs/Data Structures

- Public APIs include `ras_aca_sw_init()`, `ras_aca_sw_fini()`, `ras_aca_hw_init()`, `ras_aca_hw_fini()`, `ras_aca_update_ecc()`, `ras_aca_get_block_ecc_count()`, `ras_aca_clear_block_new_ecc_count()`, `ras_aca_clear_all_blocks_ecc_count()`, `ras_aca_mark_fatal_flag()`, and `ras_aca_clear_fatal_flag()`.
- `struct ras_aca`, `struct aca_block`, `struct aca_block_info`, `struct aca_bank_reg`, and `struct aca_block_ecc` define ACA state and per-block ECC storage.
- Static helpers parse MCA banks, match banks to blocks, log register dumps, update counts, detect duplicate UE-in-fatal cases, and aggregate ECC across AIDs.
- `ACA_MARK_FATAL_FLAG` and `ACA_MARK_UE_READ_FLAG` track fatal/error-read state.

## Control Flow

- Software init selects an IP-specific `ras_aca_ip_func`, allocates ACA state, creates block handles from the IP function's block-info table, and initializes ECC counters.
- Hardware update paths dump valid MCA banks through MP1 callbacks, parse each bank through the matching block parser, log bad banks, update CE/UE/DE counts, and trigger platform notifications where needed.
- Query paths retrieve per-block ECC counters and aggregate across socket/AID/XCD dimensions.
- Clear paths reset accumulated or new ECC counters for one block or all blocks.

## Dependencies

- Depends on MP1 valid-bank count/dump callbacks, rascore event notification, log-ring support, block-name helpers, and ACA IP-specific functions such as `ras_aca_func_v1_0`.
- Uses `ras_core_context` configuration for socket/AID/XCD dimensions and poison/fatal behavior.
- Depends on `ras_aca.h` data structures and IP-specific register parsing from `ras_aca_v1_0.c`.

## Integration Points

- Called by rascore lifecycle and ECC-update paths.
- Feeds `ras_cmd_get_block_ecc_info()` and all-block ECC command responses.
- Emits logs and platform notifications that AMDGPU manager code turns into bad-page work, reset, RMA, or DPM updates.

## Risks

- MCA bank parsing is hardware-specific; wrong block matching can attribute ECC errors to the wrong RAS block.
- Fatal/UE deduplication changes counting behavior during fatal events and must stay aligned with interrupt sequencing.
- Multi-dimensional ECC arrays depend on socket/AID/XCD limits from manager config; incorrect sizing can lose counts.
- Clearing counters affects subsequent command responses and threshold logic.

## Test/Build Signals

- Build signal: links with ACA IP function tables, MP1 callbacks, log-ring, and rascore notification helpers.
- Runtime signal: ACA update logs decoded bad banks, ECC counts increase for expected blocks, and command queries report matching CE/UE totals.
- Failure signal: unsupported ACA IP version, zero bank counts on error injection, or mismatched block names indicate parser/configuration problems.
