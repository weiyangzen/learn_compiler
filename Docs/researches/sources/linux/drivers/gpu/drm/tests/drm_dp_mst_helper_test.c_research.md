# Research: sources/linux/drivers/gpu/drm/tests/drm_dp_mst_helper_test.c

## Purpose

This file tests DisplayPort MST helper calculations and sideband request encode/decode behavior. It covers PBN calculation from mode clock and bpp, VC payload bandwidth fixed-point divisors for DP link rates and lane counts, and round-trip serialization of multiple DP MST sideband request body variants.

## Important APIs and Data Structures

- `struct drm_dp_mst_calc_pbn_mode_test` parameterizes clock, bpp, DSC flag, and expected PBN output for `drm_dp_calc_pbn_mode()`.
- `struct drm_dp_mst_calc_pbn_div_test` parameterizes link rate, lane count, and expected `fixed20_12` value for `drm_dp_get_vc_payload_bw()`.
- `struct drm_dp_mst_sideband_msg_req_test` parameterizes `struct drm_dp_sideband_msg_req_body` values used by sideband encode/decode tests.
- `sideband_msg_req_equal()` compares decoded request bodies, using manual field and pointed-buffer comparisons for request types containing dynamically allocated byte arrays.
- `drm_test_dp_mst_msg_printf()` adapts `struct drm_printer` output to KUnit error logging for debug dumps on mismatch.
- The main exercised APIs are `drm_dp_calc_pbn_mode()`, `drm_dp_get_vc_payload_bw()`, `drm_dp_encode_sideband_req()`, `drm_dp_decode_sideband_req()`, and `drm_dp_dump_sideband_msg_req_body()`.

## Control Flow

The PBN mode and payload bandwidth tests are table-driven and compare helper outputs against hard-coded expected values. The sideband test allocates an output request body and transmit message, encodes the parameterized input request, decodes it, and compares the original and decoded request. On mismatch it dumps expected and actual request bodies through the KUnit-backed DRM printer. It explicitly frees decoded buffers for DPCD write, remote I2C read transaction buffers, and remote I2C write requests.

## Dependencies

The file includes KUnit, DRM DP MST helper headers, DRM print support, and the internal DP MST topology header. It relies on DP MST request type definitions such as `DP_ENUM_PATH_RESOURCES`, `DP_ALLOCATE_PAYLOAD`, `DP_REMOTE_DPCD_READ`, `DP_REMOTE_I2C_READ`, and `DP_QUERY_STREAM_ENC_STATUS`, plus kernel memory helpers for decoded allocations.

## Integration Points

These tests sit at the DP MST protocol boundary. The calculation tests protect bandwidth math consumed by MST payload allocation. The sideband tests protect the internal protocol marshalling path used to send requests through MST topology managers and verify that pointer-bearing requests survive encode/decode without losing nested transaction data.

## Risks

Expected fixed-point bandwidth values are tightly coupled to DP standard formulas and truncation behavior. Sideband comparisons require manual handling of nested pointer fields; missing a new pointer-bearing request member would make a raw `memcmp()` path unsafe or incomplete. The `dsc` field is present in the PBN mode case descriptions but not passed directly to `drm_dp_calc_pbn_mode()`, so the parameter table documents DSC expectations without independently toggling helper behavior.

## Test and Build Signals

The suite is named `drm_dp_mst_helper` and is registered with `kunit_test_suite()`. Build success requires DP MST helper and internal topology headers. Runtime signals include exact PBN integers, exact `fixed20_12.full` payload bandwidth values across link rates and lane counts, successful sideband decode return values, and structural equality after encode/decode for all parameterized sideband request cases.
