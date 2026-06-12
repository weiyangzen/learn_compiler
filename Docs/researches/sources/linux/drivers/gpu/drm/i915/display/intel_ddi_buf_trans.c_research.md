# Research: sources/linux/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.c

## Purpose

`intel_ddi_buf_trans.c` provides the DDI buffer translation tables and selection logic used by i915 DDI signal-level programming. It does not program registers directly. Instead, it maps platform, PHY type, output type, link rate, and panel VBT flags to a `struct intel_ddi_buf_trans` table, then installs the selected-table callback on each `struct intel_encoder`.

## Important APIs and Data Structures

- Public functions are `intel_ddi_buf_trans_init()` and `is_hobl_buf_trans()`.
- Static table variables contain `union intel_ddi_buf_trans_entry` arrays for platform and PHY families: HSW/BDW/SKL/KBL/BXT legacy DDI, ICL/TGL/RKL/ADL combo PHY, ICL MG PHY, TGL/ADLP DKL PHY, DG2/MTL SNPS/CX0-style entries, and XE3 LPD LT PHY.
- `struct intel_ddi_buf_trans` instances wrap each entry array with `num_entries` and optional `hdmi_default_entry`.
- Selector helpers include `hsw_get_buf_trans()`, `bdw_get_buf_trans()`, `skl_*_get_buf_trans()`, `kbl_*_get_buf_trans()`, `bxt_get_buf_trans()`, `icl_get_combo_buf_trans()`, `icl_get_mg_buf_trans()`, `ehl_get_combo_buf_trans()`, `jsl_get_combo_buf_trans()`, `tgl_get_combo_buf_trans()`, `dg1_get_combo_buf_trans()`, `rkl_get_combo_buf_trans()`, `adls_get_combo_buf_trans()`, `adlp_get_combo_buf_trans()`, `tgl_get_dkl_buf_trans()`, `adlp_get_dkl_buf_trans()`, `dg2_get_snps_buf_trans()`, `mtl_get_c10_buf_trans()`, `mtl_get_c20_buf_trans()`, and `xe3plpd_get_lt_buf_trans()`.
- Panel feature helpers `use_edp_hobl()` and `use_edp_low_vswing()` consult the attached eDP connector panel VBT state and DP HOBL failure state.

## Control Flow

The main control path is `intel_ddi_buf_trans_init()`. During DDI encoder initialization, it inspects display platform and encoder PHY type, then assigns `encoder->get_buf_trans` to the appropriate selector. Later, signal-level programming in `intel_ddi.c` calls that callback with an encoder and CRTC state.

Each selector first determines output category: HDMI uses HDMI-specific tables, eDP may use HOBL or low-voltage-swing tables, analog/FDI uses FDI tables on older platforms, and normal DP uses DP tables. Many DP/eDP selectors further branch on `crtc_state->port_clock`, for example selecting RBR/HBR versus HBR2/HBR3/UHBR tables. Type-C and PHY-specific selectors distinguish combo, MG, DKL, SNPS, C10/C20, and LT PHYs.

The static helper `intel_get_buf_trans()` returns the selected table and writes its entry count to the caller. For Skylake/Kabylake DP paths, `_skl_get_buf_trans_dp()` clamps the usable entry count because only ports A and E can select the tenth DP translation register.

`is_hobl_buf_trans()` returns true only for the TGL combo PHY eDP HBR2 HOBL table. `intel_ddi.c` uses this to track whether HOBL is active in DP state.

## Dependencies

The file includes `intel_cx0_phy.h`, `intel_ddi.h`, `intel_ddi_buf_trans.h`, `intel_de.h`, `intel_display_types.h`, `intel_display_utils.h`, `intel_dp.h`, and `intel_lt_phy.h`. The selection logic depends on platform flags and helpers such as `DISPLAY_VER()`, `HAS_LT_PHY()`, `intel_encoder_is_combo()`, `intel_encoder_is_c10phy()`, `intel_crtc_has_type()`, `intel_crtc_has_dp_encoder()`, `intel_dp_is_uhbr()`, and VBT-derived eDP panel flags.

## Integration Points

- `intel_ddi_init()` calls `intel_ddi_buf_trans_init()` after signal-level callback selection.
- `intel_ddi_level()` and signal-level programming functions in `intel_ddi.c` consume `encoder->get_buf_trans`.
- New PHY programming modules consume entries by union member: HSW-style fields for legacy DDI, BXT fields for DPIO, ICL fields for combo PHY, MG fields for MG PHY, DKL fields for DKL PHY, SNPS fields for DG2/MTL C10/C20, and LT fields for XE3 LPD.
- VBT panel settings influence eDP low-vswing and HOBL table selection.

## Risks

- The tables are hardware calibration data; a single incorrect value or wrong table selection can cause link training failures, display noise, or HDMI/DP interoperability problems.
- Selectors are order-sensitive. More specific platform and PHY checks in `intel_ddi_buf_trans_init()` must precede generic display-version checks.
- HDMI defaults differ by table. Callers must clamp `intel_bios_hdmi_level_shift()` results against `num_entries`, as done in `intel_ddi_level()`.
- eDP HOBL selection depends on both VBT enablement and `intel_dp->hobl_failed`; stale HOBL state could select an unsuitable table.
- Port-clock thresholds encode link-rate assumptions; DP2/UHBR and newer PHY additions need matching table and selector updates.

## Test and Build Signals

- Compile coverage should include all union members in `intel_ddi_buf_trans.h` and the selector assignments in `intel_ddi_buf_trans_init()`.
- Runtime validation is mostly hardware driven: DP/eDP link training at RBR/HBR/HBR2/HBR3/UHBR, HDMI TMDS modes, low-vswing eDP panels, HOBL panels, Type-C DP-alt/TBT paths, and platform-specific PHYs.
- Diagnostic signals come indirectly from DDI/DP training failures, unsupported signal-level warnings, FEC/link retries, and display bring-up failures in `intel_ddi.c`.
