# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_sp.c

## Purpose
This file is the host-side bridge that builds AtomISP SP pipeline state, stage descriptors, frame-buffer metadata, host/SP communication fields, IRQ masks, and SP startup state. It translates host pipeline objects into SP DMEM/DDR structures consumed by CSS firmware.

## Important APIs/Data Structures
Global SP staging objects include `sh_css_sp_group`, `sh_css_sp_stage`, `sh_css_isp_stage`, `sh_css_sp_output`, and `per_frame_data`. Public APIs include `sh_css_sp_init_pipeline()`, `sh_css_sp_uninit_pipeline()`, `sh_css_sp_start_binary_copy()`, host2sp frame update helpers, IRQ-mask APIs, `sh_css_sp_start_isp()`, `sh_css_sp_is_running()`, and DMA debug mask helpers. Internal helpers copy frame planes, binary info, stage memory interfaces, and buffer sources into SP structures.

## Control Flow
Pipeline initialization validates stages, derives the input formatter index from input mode and MIPI port, clears the SP thread pipeline, counts stages, initializes group configuration, fills metadata and queue IDs, then iterates each stage. SP-copy stages route to raw/isys copy setup; ISP/firmware stages route through binary information and parameter memory setup. Each stage is stored to DDR, the group is stored, and per-frame data is later pushed into SP DMEM before starting the SP.

## Dependencies
The file depends on HMM/MMU access, SP control, CSS binary and pipeline metadata, event definitions, input formatter/isys conversion, GDC LUTs, frame conversion helpers, debug logging, atomisp device logging, and generated ISP config/state headers.

## Integration Points
It integrates CSS pipe setup with firmware-visible `host_sp_communication`, SP thread selection, internal buffer queues, event IRQ masks, copy pipelines, metadata handling, and MMU cache invalidation. Other AtomISP CSS code calls these APIs while configuring streams, starting firmware, and updating continuous/offline frame pools.

## Risks
Many offsets are computed into firmware ABI structures, so layout drift breaks host/SP communication. Global mutable staging objects make concurrent pipeline construction risky. Several paths rely on assertions and comments noting missing error propagation. Queue IDs, metadata sizes, MIPI frame counts, and pipe numbers must stay inside firmware-defined limits.

## Test and Build Signals
Build signals include generated CSS headers and firmware ABI symbols resolving. Runtime signals include successful SP startup, correct stage graph dumps, host2sp command readiness, valid IRQ-mask reads/writes, working raw/isys/binary copy, and no SP hangs after MMU cache invalidation.
