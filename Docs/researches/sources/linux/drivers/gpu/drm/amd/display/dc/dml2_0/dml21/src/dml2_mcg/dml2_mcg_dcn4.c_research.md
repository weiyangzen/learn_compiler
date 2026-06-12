# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.c

## Purpose
`dml2_mcg_dcn4.c` builds the DCN4 minimum clock table that maps DRAM bandwidth states to minimum DCFCLK/FCLK and fixed/max clock metadata.

## Important APIs/Data Structures
- Exported API: `mcg_dcn4_build_min_clock_table(struct dml2_mcg_build_min_clock_table_params_in_out *in_out)`.
- Internal `build_min_clock_table()` populates `struct dml2_mcg_min_clock_table` from `struct dml2_soc_bb`.
- `uclk_to_dram_bw_kbps()` converts UCLK and DRAM channel geometry to bandwidth.
- Fine-grained and coarse-grained builders populate `dram_bw_table.entries[]` differently depending on DCFCLK/FCLK/UCLK table shapes.

## Control Flow
The exported function delegates to `build_min_clock_table()`. The builder validates inputs, table sizes, and minimum DCFCLK/FCLK entries; fills fixed clocks and max spread-spectrum clocks; detects fine-grained versus equal coarse clock-state tables; then builds, clamps, prunes invalid states, and removes duplicate entries.

## Dependencies
The file includes `dml2_mcg_dcn4.h` and `dml_top_soc_parameter_types.h`. It depends on SOC clock tables, DRAM parameters, QoS derate percentages, return/fabric bus widths, and `DML_MCG_MAX_CLK_TABLE_SIZE`.

## Integration Points
The MCG factory assigns this builder to DCN40, DCN4 stage2, and auto-DRR/SVP projects. DPMM uses the resulting min clock table for latency minimums and DRAM bandwidth to UCLK conversion.

## Risks
- The builder assumes required clock tables such as DISPCLK/DPPCLK/DCFCLK/FCLK have valid counts before indexing their last entries.
- `round_up_to_quantized_values()` returns 0 if no quantized value is greater than the requested value, which can affect later pruning and minimum clamping.
- Duplicate pruning shifts entries using `entries[j + 1]`, so loop bounds must remain consistent with the allocated table size.
- Fine-grained table calculations rely on derate percentages and bus widths being nonzero.

## Test/Build Signals
Useful tests cover equal coarse tables, fine-grained DCFCLK/FCLK tables, max-FCLK clamping, duplicate-state pruning, invalid oversized UCLK tables, and empty/undersized required clock tables. Build signals are successful factory linkage and DPMM consumption of the generated table.
