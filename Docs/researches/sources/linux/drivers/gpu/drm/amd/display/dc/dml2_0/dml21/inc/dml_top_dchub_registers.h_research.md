# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_dchub_registers.h

## Purpose

This header defines the top-level DCHUB register programming data structures produced by DML2.1 calculations and consumed by display programming code. The fields are register-shaped `uint32_t` values, plus a few booleans, grouped by hardware block role: DLG timing, TTU QoS, arbitration, request queue setup, MCache mapping, per-pipe register sets, and global watermark register sets.

## Important APIs/data structures

- `struct dml2_display_dlg_regs` carries display logic generator timing and prefetch register values: reference cycles per line or request group, destination line positions, PTE/VM timing, meta chunk timing, cursor timing helpers, and dynamic metadata timing.
- `struct dml2_display_ttu_regs` describes TTU and QoS request delivery values for luma, chroma, cursor, and prefetch paths, including fixed QoS levels and ramp-disable bits.
- `struct dml2_display_arb_regs` describes global arbitration knobs such as outstanding request limits, saturation level, CompBuf sizing, SDPIF throttling, deep sleep hysteresis, and p-state stall threshold.
- `struct dml2_display_rq_regs` and nested `dml2_display_plane_rq_regs` describe per-plane luma/chroma request queue chunk, group, swath, PTE row, meta chunk, expansion, base-address, unbounded request, PTE buffer, and one-row-for-frame settings.
- `struct dml2_display_mcache_regs` and `struct dml2_hubp_pipe_mcache_regs` describe main and MALL MCache IDs and split locations for plane0 and plane1 on a HUBP pipe.
- `struct dml2_dchub_per_pipe_register_set` packages RQ, TTU, DLG, and DET size for one pipe.
- `struct dml2_dchub_watermark_regs`, `enum dml2_dchub_watermark_reg_set_index`, and `struct dml2_dchub_global_register_set` package global watermarks and arbitration data.

## Control flow

This file contains no executable control flow. It is a data contract. In the listed implementation file, `core_dcn4_mode_programming()` and `pack_mode_programming_params_with_implicit_subvp()` allocate entries in a `dml2_display_cfg_programming.pipe_regs` array, zero each `dml2_dchub_per_pipe_register_set`, and ask calculation helpers to populate pipe register contents. They also populate `dml2_dchub_global_register_set` with arbitration and watermark values. The MCache register structures are related to top-level MCache programming outputs declared in `dml_top_types.h`.

## Dependencies

The header includes `dml2_external_lib_deps.h` for fixed-width integer and boolean types. It intentionally avoids algorithm dependencies: all calculation and ownership logic lives outside the header.

## Integration points

- `dml_top_types.h` embeds `dml2_dchub_per_pipe_register_set`, `dml2_dchub_global_register_set`, and `dml2_hubp_pipe_mcache_regs` in public programming output structures.
- `dml2_core_dcn4.c` fills global arbitration/watermarks and per-pipe DCHUB register sets during mode programming.
- Register writers downstream can consume the resulting structures without knowing DML calculation internals.

## Risks

- Field order and type widths are part of an implicit ABI between calculation code and register programming code; changing names, sizes, or grouping can silently misprogram hardware if consumers are not updated.
- Many fields encode fixed-point or hardware-specific register formats, but the header does not document scaling. Callers must know the expected encoding from calculation helpers or register specs.
- `DML2_DCHUB_WATERMARK_SET_NUM` fixes the global watermark array at four sets; adding hardware watermark sets requires updating both enum and all producers/consumers.
- The comment that these are calculated register values means validation should happen before assignment. The structures themselves do not enforce range or encoding constraints.

## Test/build signals

- Build signal: this header should compile wherever `dml_top_types.h` is included; missing `uint32_t` or `bool` definitions point to `dml2_external_lib_deps.h` integration issues.
- Functional signal: mode programming should produce nonzero, hardware-plausible DLG/TTU/RQ/watermark fields for active planes, and zeroed unused pipe slots.
- Regression signal: compare generated register values before and after changes for representative luma-only, luma/chroma, DCC, MRQ, cursor, MALL, and multi-pipe cases.
