# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu_buffer.c

## Purpose
This file centralizes Iris firmware/internal buffer sizing and buffer-count decisions for decoder and encoder sessions across VPU generations. It translates codec, resolution, pixel format, pipe count, stage, rate-control mode, rotation, scaling, and generation into byte sizes for firmware buffer types.

## Important APIs/data structures
Exported APIs are `iris_vpu_buf_size()`, `iris_vpu33_buf_size()`, `iris_vpu4x_buf_size()`, and `iris_vpu_buf_count()`. The local `struct iris_vpu_buf_type_handle` maps `enum iris_buffer_type` values to sizing functions. Major helper families calculate decoder BIN/COMV/NON_COMV/LINE/PERSIST/DPB/PARTIAL buffers, encoder BIN/COMV/NON_COMV/LINE/ARP/VPSS/SCRATCH buffers, UBWC metadata, AV1 IBC, and VPU4x-specific line/persist sizes.

## Control flow
Sizing dispatch first selects decoder versus encoder tables, then looks up the requested buffer type and calls its handler. Generation-specific exported functions override selected handlers: VPU33 uses alternate encoder line sizing, while VPU4x uses alternate decoder line/persist and encoder line sizing. Count dispatch returns fixed or codec-dependent counts, with decoder output count driven by firmware minimums, VP9/AV1 defaults, split mode, and DPB needs.

## Dependencies
It depends on `iris_instance.h`, `iris_vpu_buffer.h`, and HFI Gen1/Gen2 define headers for firmware constants, codec IDs, alignments, and buffer formula constants.

## Integration points
Platform data points `get_vpu_buffer_size` at one of the exported sizing functions. Decoder and encoder init/set-format paths call `iris_get_buffer_size()` and `iris_vpu_buf_count()`. Stream-on paths allocate internal buffers according to platform internal buffer type tables.

## Risks
The formulas are dense and hardware-specific; integer overflow, wrong alignment, wrong codec constant, or stale pipe count can under-allocate firmware buffers. Several paths assume 8-bit sizing unless ten-bit or opaque cases are accounted for explicitly. Generation-specific overrides must stay aligned with selected `vpu_ops`.

## Test/build signals
Build tests catch symbol and constant drift. Runtime validation needs high-resolution H.264/HEVC/VP9/AV1 decode, H.264/HEVC encode, AV1 DRAP/film-grain cases, rotation/scaling encode, split-mode decode, VPU33/VPU4x platforms, and stress tests for DRC where firmware minimum output counts change.
