# Research: sources/linux/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.c

## Purpose
This file implements the DCN 4.2 SOC/IP translator. It produces DML2 SOC bounding-box and IP capability data from DCN42 static tables and applies runtime clock manager data plus shared DCN401 VBIOS/software-policy overrides.

## Important APIs/Data Structures
- `dcn42_get_soc_bb()` fills `struct dml2_soc_bb`.
- `dcn42_construct_soc_and_ip_translator()` installs the DCN42 translator function table.
- Static helper `dcn42_convert_dc_clock_table_to_soc_bb_clock_table()` converts SMU/DC clock data into the DML SOC clock table and vmin clock limits.
- Static data includes `dml2_socbb_dcn42`, `dml_dcn42_variant_a_soc_qos_params`, `dcn42_ddr5_power_management_parameters`, and `dml2_dcn42_max_ip_caps`.

## Control Flow
`dcn42_get_soc_bb()` copies the DCN42 default SOC bounding box and QoS parameters, then calls `apply_soc_bb_updates()`. Runtime updates first write dprefclk, VCO speed, MALL allocation, and SMU clock table data. The DCN42 clock conversion pairs FCLK with DCFCLK by selecting an active FCLK value that aims for at least 2x DCFCLK, fills UCLK and WCK ratio entries, treats DISPCLK and DPPCLK as fine-grain two-point tables from zero to max, updates DISPCLK vmin, fills DTBCLK/SOCCLK, and records DRAM channel metadata. If VRAM type is DDR5, DDR5 power-management parameters replace the defaults. VBIOS and software-policy updates are then applied via DCN401 helper functions.

## Dependencies
The file includes the DCN42 translator header, the DCN401 translator header for shared update helpers, and `bounding_boxes/dcn42_soc_bb.h`. It depends on clock manager state, `clk_bw_params`, DML2 SOC/IP types, DC caps, VRAM type identifiers, and FPU guard enforcement.

## Integration Points
The generic translator factory selects this implementation for `DCN_VERSION_4_2`. DML2 uses the installed `.get_soc_bb` and `.get_ip_caps` callbacks for mode validation and bandwidth decisions. DCN42 resource construction enables native SOC bounding-box construction so these translated values can feed DML2.

## Risks
`dcn42_update_soc_bb_with_values_from_clk_mgr()` dereferences `dc->clk_mgr->bw_params` after the SMU-present block to inspect `vram_type`; if `bw_params` can be null even when SMU data is absent, this path needs guarding. Fine-grain DISPCLK/DPPCLK behavior overwrites the previously filled table shape, so consumers must expect the synthetic two-entry representation. FCLK selection depends on available FCLK entries and may reuse the maximum seen so far when inactive DPM levels are zero.

## Test/Build Signals
Build signals include successful FPU compilation and resolution of DCN42 bounding-box symbols. Runtime signals include expected SOC BB defaults, SMU-derived clock table conversion, DDR5 power parameter selection on DDR5 systems, VBIOS/software overrides taking priority, and `dml2_dcn42_max_ip_caps` returned through `.get_ip_caps`.
