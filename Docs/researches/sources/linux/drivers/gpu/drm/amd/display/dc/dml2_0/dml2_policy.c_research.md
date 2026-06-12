# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.c

## Purpose
This file builds DML2.0 policy defaults and synthesizes SoC clock/bandwidth state tables from PMFW or bounding-box inputs. It converts sparse DCFCLK/FCLK/UCLK points into sorted mode-library states that can be searched by bandwidth.

## Important APIs and data structures
- `dml2_policy_build_synthetic_soc_states()` is the public state-table builder.
- `build_unoptimized_policy_settings()` initializes default `struct dml_mode_eval_policy_st` values before mode support and optimization.
- Internal helpers `get_optimal_ntuple()`, `calculate_net_bw_in_mbytes_sec()`, `insert_entry_into_table_sorted()`, and `remove_entry_from_table_at_index()` derive dependent clocks and maintain a bandwidth-sorted `struct soc_states_st`.
- Public inputs are `struct dml2_policy_build_synthetic_soc_states_params` and scratch storage from `struct dml2_policy_build_synthetic_soc_states_scratch`.

## Control flow
Synthetic-state construction first scans `in_states` for maximum clocks and counts UCLK/FCLK DPM levels. It rejects missing core maximum clocks, resets the output table, seeds an entry with maximum display-related clocks, inserts DCFCLK STAs, inserts UCLK DPMs, inserts either all FCLK DPMs or only the maximum FCLK, then prunes unsupported states. It rounds UCLK and coarse-grained FCLK to available DPMs, clamps FCLK/DCFCLK to minimums, and removes neighboring duplicate clock triples.

Policy initialization sets per-plane MPC/ODM/immediate-flip/pstate preferences and then sets global policy booleans for requesting, pstate, synchronization, DCC assumptions, and prefetch acceleration. DCN35/DCN36/DCN351 override a few defaults to match their spreadsheet/model expectations.

## Dependencies
The file includes `dml2_policy.h`, which brings in DML core structs. It depends on DML enum values such as `dml_odm_use_policy_combine_as_needed`, `dml_prefetch_support_uclk_fclk_and_stutter_if_possible`, and project IDs.

## Integration points
`dml2_translation_helper.c` calls `dml2_policy_build_synthetic_soc_states()` when native SoC state construction is used for projects outside the independent DCN35/DCN36 handling. `dml2_wrapper_fpu.c` calls `build_unoptimized_policy_settings()` before each mode-support pass.

## Risks
- Table insertion does not visibly guard against exceeding `__DML_MAX_STATE_ARRAY_SIZE__`.
- The code assumes state arrays are populated densely enough for `num_uclk_dpms` and `num_fclk_dpms` indexing.
- The "optimal n-tuple" math depends on nonzero bandwidth percentages, channel counts, and bus widths.
- Policy defaults encode hardware assumptions and spreadsheet-derived behavior; wrong project selection changes validation outcomes.

## Test/build signals
Compile coverage verifies API compatibility. Functional signals include sorted non-duplicate output states, valid lowest-state selection in mode support, and expected policy changes for DCN35/DCN36/DCN351.
