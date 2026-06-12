# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c

## Purpose

This file implements the DCN401 display clock manager. It initializes DPM clock tables from SMU, builds watermark ranges, sequences bandwidth and display clock changes, programs hard-min clocks through PMFW, updates DCCG DTOs and dentist-derived display clocks, exposes clock-manager callbacks, and allocates the watermark table shared with firmware.

## Important APIs and Data Structures

- `clk_mgr_regs_dcn401`, `clk_mgr_shift_dcn401`, and `clk_mgr_mask_dcn401` describe DCN401 register access.
- `struct dcn401_clk_mgr` embeds `clk_mgr_internal` and owns a fixed-size `block_sequence` array declared in the header.
- DPM helpers include `dcn401_is_ppclk_dpm_enabled`, `dcn401_is_ppclk_idle_dpm_enabled`, `dcn401_init_single_clock`, `dcn401_get_memclk_states_from_smu`, and `dcn401_is_dc_mode_present`.
- Update sequencing is split into `dcn401_build_update_bandwidth_clocks_sequence`, `dcn401_build_update_display_clocks_sequence`, and `dcn401_execute_block_sequence`.
- Clock and register helpers include `dcn401_dump_clk_registers`, `dcn401_get_vco_frequency_from_reg`, `dcn401_get_dispclk_from_dentist`, and `dcn401_get_max_clock_khz`.
- The exported lifecycle functions are `dcn401_clk_mgr_construct`, `dcn401_init_clocks`, `dcn401_is_dc_mode_present`, `dcn401_get_max_clock_khz`, and `dcn401_clk_mgr_destroy`.

## Control Flow

Construction allocates `struct dcn401_clk_mgr`, initializes register tables, DCCG links, default DPREF/VCO values, boot clock snapshots, spread-spectrum state, bandwidth parameters, and a GART watermark table. `dcn401_init_clocks()` detects SMU, checks interface versions, queries DCFCLK/SOCCLK/DTBCLK/DISPCLK/DPPCLK DPM levels, applies debug minimums, refreshes UCLK/FCLK states, and builds watermark ranges.

Clock updates are performed in two phases. The bandwidth phase decides display count, DCFCLK, deep-sleep DCFCLK, UCLK/FCLK pstate support, FAMS/DRR state, CAB ways, active/idle/SubVP hardmins, and whether to clamp UCLK/FCLK when pstate switching is unsupported. The display phase handles boot/resume force-reset state, DTBCLK hard-min and DTO updates, DPPCLK ordering, DISPCLK hard-min programming, dentist updates, DPP DTO updates, and optional PSR wait-loop updates. Both phases populate block-sequence entries and then execute them in order.

## Dependencies

This file depends on DCCG, internal clock-manager types, DCN401 SMU messages, older DCN/DCE clock-manager helpers, register helpers, core display state, DM helpers, link service, DC state helpers, AtomBIOS firmware data, DCN401 SMU interface types, and DCN 4.1 register offset/mask headers. It uses common helpers such as `should_set_clock`, `should_update_pstate_support`, `khz_to_mhz_ceil`, `dc_state_get_pipe_subvp_type`, `resource_get_otg_master_for_stream`, and BIOS spread-spectrum callbacks.

## Integration Points

The `dcn401_funcs` table plugs this implementation into the display core for clock initialization, updates, register dumps, watermark notifications, memory-clock hard-min controls, SMU presence checks, DC-mode detection, and max-clock queries. SMU integration is through `dcn401_clk_mgr_smu_msg.c`. DCCG integration updates DPP and DTB DTOs. BIOS integration supplies spread-spectrum information and VRAM fallback channel data. Resource-pool integration refreshes the bandwidth bounding box after memory/FCLK state reads.

## Risks

The block sequence has a fixed maximum size of 30; the builders do not visibly guard every increment against overflow, so adding steps requires size review. Several hard-min and DPM decisions depend on exact SMU version and ASIC revision checks. Clock-lowering order is subtle: DPP DTOs must be changed before or after hard-min changes depending on direction. Static inspection of this source found apparent build-breaking duplication: `dcn401_init_clocks()` declares `unsigned int i;` twice in the same scope, `dcn401_smu_get_hard_min_status()` is in another file but affects this path, and `dcn401_clock_read_ss_info()` contains duplicated `if (ss_info_num)` text with suspicious brace structure in the viewed source. These should be verified before relying on this subset as buildable.

## Test and Build Signals

Build validation should compile DCN401 with `-Werror`-style duplicate declaration checks and ensure the clock-manager function table signature matches the core interface. Runtime signals include SMU version/interface checks, nonzero DPM level counts, valid DC-mode limits, successful watermark transfer, correct UCLK/FCLK hard-min acknowledgements, no block sequence overflow, and clean display mode transitions for both raising and lowering DISPCLK/DPPCLK. Auto-DPM logs provide additional instrumentation when enabled.
