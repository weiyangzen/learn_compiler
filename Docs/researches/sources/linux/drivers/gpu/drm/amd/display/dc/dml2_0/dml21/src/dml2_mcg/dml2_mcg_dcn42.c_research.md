# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.c

## Purpose
`dml2_mcg_dcn42.c` builds the DCN42 minimum clock table, using WCK ratio-aware DRAM bandwidth conversion and a coarse-grained FCLK-indexed state table.

## Important APIs/Data Structures
- Exported API: `mcg_dcn42_build_min_clock_table(struct dml2_mcg_build_min_clock_table_params_in_out *in_out)`.
- Internal `uclk_to_dram_bw_kbps()` multiplies UCLK by channel geometry, WCK ratio, and a factor of 2.
- `build_min_clk_table_coarse_grained()` populates each DRAM bandwidth table entry with pre-derate bandwidth, minimum UCLK, DCFCLK, and FCLK.
- `struct dml2_mcg_min_clock_table` receives fixed clocks, max clocks, spread-spectrum adjusted max clocks, and DRAM bandwidth entries.

## Control Flow
The exported function delegates to the internal builder. The builder validates pointers and UCLK table size, fills fixed and max clock values, then calls the coarse builder. The coarse builder iterates over FCLK states; if FCLK has more entries than UCLK, it repeats the last UCLK bandwidth/minimum for remaining FCLK states.

## Dependencies
The file includes `dml2_mcg_dcn42.h` and `dml_top_soc_parameter_types.h`. It depends on SOC clock tables including `wck_ratio`, DRAM configuration, fixed clock MHz fields, and spread-spectrum percentages.

## Integration Points
The MCG factory selects this builder for `dml2_project_dcn42`. DPMM later uses the table for latency-index minimums and UCLK mapping.

## Risks
- The builder indexes last entries of DISPCLK, DPPCLK, DCFCLK, and FCLK without explicit zero-count guards.
- WCK ratio is indexed alongside UCLK in the coarse builder; mismatched WCK/UCLK counts could produce invalid reads.
- The table-size check only compares UCLK count with `DML_MCG_MAX_CLK_TABLE_SIZE`, while iteration uses FCLK count.
- Repeating the last UCLK for extra FCLK states is intentional but should be covered by tests because it changes monotonicity assumptions.

## Test/Build Signals
Tests should cover equal and unequal FCLK/UCLK counts, valid WCK ratio tables, zero optional DSC/DTB/PHY tables, and oversized clock-table rejection. Build signals include successful factory dispatch for DCN42.
