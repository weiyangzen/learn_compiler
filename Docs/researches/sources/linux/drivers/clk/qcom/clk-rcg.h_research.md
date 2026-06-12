# Research: sources/linux/drivers/clk/qcom/clk-rcg.h

## Purpose
- Declares the frequency-table formats, M/N/pre-divider/source-selector descriptors, and RCG container structs used by both `clk-rcg.c` and `clk-rcg2.c`.
- Defines the shared API surface for Qualcomm root clock generators, dynamic RCGs, RCG2s, and DFS registration.

## Important APIs/Data Structures
- `struct freq_tbl`, `struct freq_conf`, and `struct freq_multi_tbl` describe single-configuration and multi-configuration frequency tables.
- `struct mn`, `struct pre_div`, and `struct src_sel` capture register geometry for M/N counters, pre-dividers, and source selectors.
- `struct clk_rcg`, `struct clk_dyn_rcg`, `struct clk_rcg2`, and `struct clk_rcg2_gfx3d` represent progressively newer hardware blocks.
- `struct clk_rcg_dfs_data` and `DEFINE_RCG_DFS()` support DFS-capable RCG registration.
- The header declares all exported ops tables from both implementation files, making it the main public contract for QCOM RCG-based clocks.

## Control Flow
- SoC drivers fill one of the declared structs with register offsets, parent maps, and frequency tables, then assign one of the exported ops tables during clock registration.
- DFS-capable controllers may call `qcom_cc_register_rcg_dfs()` after regmap creation to swap selected RCGs into DFS-specific ops at runtime.

## Dependencies
- Depends on `<linux/clk-provider.h>` and `clk-regmap.h`.
- Consumers also rely on helper functions from `common.h` indirectly through the implementations.

## Integration Points
- This header is the shared declaration layer for both old and new RCG implementations and for many SoC clock-controller drivers.
- The union inside `struct clk_rcg2` allows the same runtime object to point to either simple or multi-configuration frequency tables, which is important for display and link clocks.
- The `safe_src_index`, `parked_cfg`, and `hw_clk_ctrl` fields in `struct clk_rcg2` support shared/parked RCG use cases implemented in `clk-rcg2.c`.

## Risks
- The data structures are low-level and hardware-centric; invalid widths, shifts, or source maps can produce subtle runtime errors.
- Declaring all ops families in one header makes it easy to choose an inappropriate one if the hardware semantics are not fully understood.

## Test/Build Signals
- Build success across many QCOM clock drivers is the main signal that the declarations remain consistent.
- Runtime correctness is delegated to the implementation files and the static data supplied by each controller driver.
