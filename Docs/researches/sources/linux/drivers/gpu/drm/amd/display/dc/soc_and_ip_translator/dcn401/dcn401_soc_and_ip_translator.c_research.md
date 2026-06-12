# Research: sources/linux/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.c

## Purpose
This file implements the DCN 4.01 SOC/IP translator. It produces a DML2 SOC bounding box and IP capabilities by starting from static DCN401 tables, then overriding selected values with runtime clock manager, VBIOS, and software-policy data.

## Important APIs/Data Structures
- `dcn401_get_soc_bb()` fills `struct dml2_soc_bb`.
- `dcn401_update_soc_bb_with_values_from_clk_mgr()` applies runtime clock manager data.
- `dcn401_update_soc_bb_with_values_from_vbios()` applies firmware clock/reference and latency values.
- `dcn401_update_soc_bb_with_values_from_software_policy()` applies `dc->bb_overrides`.
- `dcn401_construct_soc_and_ip_translator()` installs the DCN401 function table.
- Static data includes `dml2_socbb_dcn401`, `dml_dcn4_variant_a_soc_qos_params`, and `dml2_dcn401_max_ip_caps`.

## Control Flow
`dcn401_get_soc_bb()` copies the default SOC bounding box and QoS parameters, then calls `apply_soc_bb_updates()`. Updates are ordered from lower to higher priority: clock manager data, VBIOS data, then software policy overrides. Clock table conversion copies DCFCLK, FCLK, UCLK, DISPCLK, DPPCLK, DTBCLK, and SOCCLK levels from SMU-provided `clk_bw_params`, converts MHz to kHz, zeros unused entries, optionally clips by DC-mode limits, and writes DRAM channel metadata. The IP capability path simply copies `dml2_dcn401_max_ip_caps`.

## Dependencies
The implementation includes `dcn401_soc_and_ip_translator.h` and `bounding_boxes/dcn4_soc_bb.h`. It depends on DML2 SOC/IP types, DC clock manager state, SMU-provided `clk_bw_params`, VBIOS `fw_info` and `bb_info`, software `bb_overrides`, and FPU guard enforcement through `dc_assert_fp_enabled()`.

## Integration Points
The generic factory installs this translator for `DCN_VERSION_4_01`. DCN42 reuses its VBIOS and software-policy update helpers. DML2 consumers call the installed `.get_soc_bb` and `.get_ip_caps` callbacks to obtain hardware model data used by bandwidth validation and mode support.

## Risks
Clock table conversion assumes the SMU clock entries are ordered such that clipping against `dc_mode_limit` by previous entry is meaningful. If `dc_bw_params` is absent, static placeholder clocks remain. The update priority means software overrides can intentionally replace VBIOS and SMU-derived latencies. Because the code uses floating-point arithmetic for latency conversion and VCO fields, it must remain in the FPU-enabled build path.

## Test/Build Signals
Build signals include successful FPU compilation and resolution of DCN4 bounding-box symbols. Runtime signals include SOC BB values matching SMU clocks when SMU is present, VBIOS latency fields overriding static values when nonzero, software overrides taking final priority, valid DRAM channel metadata, and `dml2_dcn401_max_ip_caps` copied through `.get_ip_caps`.
