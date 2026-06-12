# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/vde.h

## Purpose

This header is the shared contract for the Tegra VDE driver. It defines hardware register constants, alignment constraints, core device/context/buffer structures, SoC format descriptors, and prototypes shared by the platform, V4L2, H.264, IOMMU, and DMABUF-cache implementation files.

## Important APIs/Data Structures

- Register constants cover BSE command/status offsets and flags such as `ICMDQUE_WR`, `CMDQUE_CONTROL`, `INTR_STATUS`, `BSE_ICMDQUE_EMPTY`, and `BSE_DMA_BUSY`.
- Alignment/size constants (`BSEV_ALIGN`, `FRAMEID_ALIGN`, `SXE_BUFFER`, `VDE_ATOM`) encode hardware buffer constraints consumed by queue preparation.
- `struct tegra_video_frame` stores decoded frame plane attachments, VDE DMA addresses, frame number, flags, and atom pitches.
- `struct tegra_coded_fmt_desc` binds coded fourcc, frame-size limits, decoded formats, and decode callbacks.
- `struct tegra_vde` is the global device state for MMIO bases, PM resources, IOMMU, IRAM, V4L2/media objects, workqueue, and DPB frame metadata.
- `struct tegra_ctx` and `struct tegra_m2m_buffer` define per-file and per-buffer runtime state.

## Control Flow

The header itself has no runtime control flow, but it shapes call flow across the driver. `vde.c` allocates and fills `struct tegra_vde`, `v4l2.c` allocates `struct tegra_ctx` and `struct tegra_m2m_buffer`, and the H.264 backend receives prepared control pointers and buffer/frame metadata through these structures.

## Dependencies

It includes kernel completion, IOVA, list, mutex, workqueue, and type headers plus V4L2/media/vb2 mem2mem headers. It forward-declares DMA/IOMMU/reset objects to avoid pulling full subsystem headers into every user.

## Integration Points

The declared functions are the explicit cross-file integration points: BO allocation/free, control data preparation, traced MMIO access, H.264 run/wait, IOMMU map/unmap, DMABUF cache map/unmap, and V4L2 init/deinit. `vb_to_tegra_buf()` is the shared conversion helper from vb2 buffers to the driver buffer wrapper.

## Risks

Layout changes in `struct tegra_vde`, `struct tegra_ctx`, or `struct tegra_m2m_buffer` affect multiple translation units. Buffer alignment constants are hardware ABI assumptions; relaxing them can create decode failures that appear only at runtime. The conditional `dma_data_direction_name()` helper is debug-only and should not become required in production paths.

## Test/Build Signals

Build signals include all Tegra VDE objects compiling against this header without incomplete-type or prototype mismatches. Runtime signals are indirect: successful queue setup and H.264 jobs indicate that the shared structure fields, format descriptors, and callback prototypes are consistent.
