# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.h

## Purpose

This header exposes the DCN30 clock-manager SMU message wrapper API.

## Important APIs/Data Structures

- Version/test APIs: `dcn30_smu_test_message()`, `dcn30_smu_get_smu_version()`, `dcn30_smu_check_driver_if_version()`, and `dcn30_smu_check_msg_header_version()`.
- Table APIs: DRAM address setters and watermark table transfer functions.
- Clock APIs: hard min/max by frequency, DPM frequency by index, DC-mode max DPM, min deep-sleep DCEF, display count, MALL refresh, DF cstate, and PME workaround.
- `struct clk_mgr_internal` is forward declared.

## Control Flow

The header has no runtime flow. It lets DCN3 clock-manager code invoke typed wrappers around the DALSMC register mailbox.

## Dependencies

The header includes `core_types.h` for fixed-width types and `bool`. The implementation depends on `dalsmc.h` and `dcn30_smu11_driver_if.h`.

## Integration Points

This is the public interface between `dcn30_clk_mgr.c` and `dcn30_clk_mgr_smu_msg.c`.

## Risks

The API exposes low-level clock IDs as `uint32_t`, so callers can pass unsupported PPCLK IDs at compile time. Return values vary between boolean success, actual MHz, and void, requiring careful caller interpretation.

## Test/Build Signals

Successful compilation of DCN30 clock-manager code against these declarations is the build signal. Runtime validation comes from SMU version checks, DPM queries, hard-min requests, and watermark transfers using the wrappers.
