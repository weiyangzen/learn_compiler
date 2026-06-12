# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.h

## Purpose

This header defines shared HEVC run state and hardware table layouts for Rockchip rkvdec HEVC decoding. It also declares helper functions for tile calculation, RPS/scaling-list assembly, reference-buffer lookup, format negotiation, and run preamble setup.

## Important APIs/Data Structures

- `struct rkvdec_rps_refs` stores long-term reference POC LSB and used flag entries.
- `struct rkvdec_rps_short_term_ref_set` is a packed hardware layout for one short-term reference picture set, with up to fifteen delta POC and used-flag pairs.
- `struct rkvdec_rps` combines 32 long-term reference entries and 64 short-term reference sets.
- `struct rkvdec_hevc_run` snapshots common run buffers plus HEVC decode params, slice params, SPS, PPS, scaling matrix, optional extended SPS RPS controls, and slice count.
- `struct scaling_factor` describes the 1360-byte HEVC scaling-list block expected by hardware.
- Function declarations expose common helpers implemented in `rkvdec-hevc-common.c`.

## Control Flow

The header has no executable flow. Its structures define the memory contracts filled by common helpers and consumed by `rkvdec-hevc.c`. During a decode run, `rkvdec_hevc_run_preamble()` populates `struct rkvdec_hevc_run`, scaling/RPS helpers fill DMA-resident table members, and the backend configures hardware base addresses for those tables.

## Dependencies

- Includes `<media/v4l2-mem2mem.h>` for buffer types and `<linux/types.h>` for fixed-width integer aliases.
- Includes `rkvdec.h` for decoder context, run state, and image-format enums.
- Depends on V4L2 HEVC control types being available through transitive kernel media headers used by implementation files.

## Integration Points

- Included by `rkvdec-hevc-common.c` and `rkvdec-hevc.c`.
- The packed `struct rkvdec_rps` layout is filled by common RPS assembly helpers for HEVC hardware paths that consume SPS short- and long-term RPS tables.
- The classic HEVC backend in this group uses `struct rkvdec_hevc_run`, `struct scaling_factor`, `get_ref_buf()`, and format/preamble helpers, while maintaining its own per-slice `struct rkvdec_rps_packet` layout in `rkvdec-hevc.c`.
- `struct scaling_factor` is embedded in `struct rkvdec_hevc_priv_tbl`, and its address is written into the hardware PPS packet.
- The run structure is the bridge between V4L2 control lookup and register programming.

## Risks

- Packed bitfield layouts are hardware ABI, so field width/order changes can silently break decoding.
- The generic type name `struct rkvdec_rps` is also used by the H.264 common header; implementation files should avoid including both codec common headers in the same translation unit.
- Array limits encode hardware capabilities: 32 long-term refs, 64 short-term sets, and 15 delta POC fields per set.
- `struct scaling_factor` byte counts and comments document expected hardware alignment; changing them requires corresponding PPS address and table-size review.

## Test/Build Signals

- Build signal: HEVC backend and common helper compilation validates struct visibility and packed layout usage.
- Static signal: private table sizes in `rkvdec-hevc.c` should remain consistent with `struct scaling_factor`.
- Runtime signal: streams with scaling matrices and complex RPS data are needed to exercise the structures beyond simple I-frame decoding.
