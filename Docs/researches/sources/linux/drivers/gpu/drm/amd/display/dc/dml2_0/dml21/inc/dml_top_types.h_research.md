# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_types.h

## Purpose

This header is the main public DML2.1 top-level type surface. It aggregates display configuration, SoC/IP parameters, policy types, DCHUB register outputs, and DMUB command types into instance lifecycle inputs, mode-support results, MCache allocation descriptors, p-state method enums, per-plane/per-stream programming outputs, global programming outputs, and top-level build operation structs.

## Important APIs/data structures

- `enum dml2_project_id` selects project/generation behavior such as DCN4 stage variants and DCN40/DCN42.
- `enum dml2_pstate_change_support`, `enum dml2_pstate_method`, and output type/rate enums encode support and programming decisions for clock/p-state and link behavior.
- `struct dml2_pmo_options` and `struct dml2_options` hold project-level PMO feature disables and override strategy lists.
- `struct dml2_initialize_instance_in_out`, `dml2_reset_instance_in_out`, and `dml2_check_mode_supported_in_out` define public lifecycle/check inputs and outputs.
- `struct dml2_mcache_surface_allocation` describes cache slice counts, wrapped X boundaries, shift granularity, global main/MALL MCache IDs, last-slice sharing, and informative meta row byte counts.
- `struct dml2_per_plane_programming` links each plane descriptor to minimum clocks, MCache allocation, DPP count, UCLK p-state support method, MALL byte requirements, per-pipe DCHUB register pointers, and optional phantom-plane programming.
- `struct dml2_per_stream_programming` links each stream descriptor to minimum clocks, global sync, ODM count, UCLK p-state method, optional phantom stream, and FAMS2 DMUB command payloads.
- `struct dml2_mode_support_info` provides detailed boolean reason flags and selected values from mode support, including ODM mode, DPP count, DSC state, output type/rate, pitch alignment, bandwidth and p-state support, and failure categories.
- `struct dml2_display_cfg_programming` is the central programming output: cloned display config, min clocks, p-state support flags, FAMS2 global config, stutter/Z8 state, global DCHUB registers, per-plane/per-stream programming arrays, per-pipe register storage, and a large informative block.
- `struct dml2_build_mode_programming_in_out`, `dml2_build_mcache_programming_in_out`, and `dml2_unit_test_in_out` define top-level operation inputs and outputs.

## Control flow

This header does not execute logic but determines how the DCN4 implementation writes results. `dml2_core_dcn4.c` fills `dml2_display_cfg_programming` by copying the input display configuration, assigning `plane_descriptor` and `stream_descriptor` pointers to the copied arrays, assigning `pipe_regs` pointers into the owned `pipe_regs` storage, filling MCache allocations from stage data, and populating phantom stream/plane substructures when implicit SubVP is active. It also writes p-state methods, ODM counts, min clock fields, bandwidth support, and informative voltage level.

## Dependencies

The header includes:

- `dml_top_display_cfg_types.h` for display input descriptors and constants.
- `dml_top_soc_parameter_types.h` for SoC and IP capability inputs.
- `dml_top_policy_types.h` for policy parameter types.
- `dml_top_dchub_registers.h` for register output structures.
- `dmub_cmd.h` for FAMS2 command payload unions and global config.

## Integration points

- Public DML entry points use the `*_in_out` structs to initialize, check support, and build programming.
- `dml2_core_dcn4.c` consumes and populates many of these structures directly in initialize, mode support, mode programming, informative population, and MCache allocation paths.
- DCHUB register programming is exposed through `dml2_display_cfg_programming.global_regs`, `pipe_regs`, and per-plane `pipe_regs` pointers.
- DMUB/FAMS2 firmware programming is exposed through `dml2_per_stream_programming` and `dml2_display_cfg_programming.fams2_global_config`.

## Risks

- Many structures contain pointers into owned arrays inside `dml2_display_cfg_programming`. Consumers must preserve the programming object lifetime while using descriptor or pipe-register pointers.
- Static arrays are sized by `DML2_MAX_PLANES` even when a field conceptually means streams or pipes. Implicit phantom expansion and multi-DPP programming must not exceed these bounds.
- `dml2_mcache_surface_allocation` has coupled arrays for slice boundaries and IDs. Counts, last-slice sharing flags, and the extra wrap element must stay consistent.
- `dml2_mode_support_info` mixes reason flags, selected modes, and derived values. Partially initialized results can be misleading unless callers zero structures before calculation.
- DMUB command unions tie this public header to firmware command layout; changes need coordination with firmware-facing consumers.

## Test/build signals

- Build signal: any translation unit including this header must have access to all included DML and DMUB type definitions.
- Mode-support signal: unsupported cases should set `cfg_support_info.is_supported` false and preserve useful reason flags in `dml2_mode_support_info`.
- Programming signal: every active plane should have a valid `plane_descriptor`, correct `num_dpps_required`, and pipe-register pointers into `pipe_regs`; every active stream should have a valid `stream_descriptor`.
- Lifetime signal: consumers should not retain per-plane/per-stream pointers after the containing `dml2_display_cfg_programming` is destroyed or reused.
