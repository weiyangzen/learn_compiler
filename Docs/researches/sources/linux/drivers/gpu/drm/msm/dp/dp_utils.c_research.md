# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_utils.c

## Purpose

`dp_utils.c` implements small DisplayPort utility routines for calculating secondary-data-packet header parity and packing SDP headers into the two 32-bit register words expected by MSM DP hardware.

## Important APIs/Data Structures

- `msm_dp_utils_get_g0_value()` and `msm_dp_utils_get_g1_value()` compute intermediate four-bit generator values from a four-bit input nibble.
- `msm_dp_utils_calculate_parity()` iterates over two or eight nibbles of input data and returns an SDP parity byte.
- `msm_dp_utils_pack_sdp_header()` combines HB0-HB3 and their parity bytes into `header_buff[0]` and `header_buff[1]` using field masks from `dp_utils.h`.
- The implementation consumes DRM's `struct dp_sdp_header`.

## Control Flow

Packing begins with the caller's four SDP header bytes. Each byte is passed to `msm_dp_utils_calculate_parity()`, which feeds nibbles through the G0/G1 transformations and accumulates `x0`/`x1` state before combining them into a parity byte. `msm_dp_utils_pack_sdp_header()` then places header and parity bytes into two 32-bit words in the order required by the generic SDP registers.

## Dependencies

The file depends on Linux integer types and `dp_utils.h` for masks, shifts, and the DRM DP helper include that defines SDP header types. It does not touch hardware directly.

## Integration Points

- `dp_panel.c` calls `msm_dp_utils_pack_sdp_header()` before writing VSC SDP headers to `MMSS_DP_GENERIC0_0` and `MMSS_DP_GENERIC0_1`.
- YUV420 output support depends on these helpers producing header words accepted by DP sinks.
- Any future generic SDP emission can reuse the same parity packing path.

## Risks

- Parity logic is bit-order sensitive; small refactors can generate packets that look well-formed in memory but fail sink validation.
- `msm_dp_utils_calculate_parity()` chooses the number of nibbles based on whether bits 8-15 are set, so callers should pass the expected header-byte width rather than arbitrary data.
- `msm_dp_utils_pack_sdp_header()` assumes `header_buff` has at least two 32-bit words.

## Test/Build Signals

- Build coverage is simple prototype and type checking.
- Functional tests should compare packed SDP header words against known-good DP SDP examples.
- Runtime signals include successful YUV420 VSC SDP negotiation and absence of sink display/colorimetry failures when YUV420 modes are selected.
