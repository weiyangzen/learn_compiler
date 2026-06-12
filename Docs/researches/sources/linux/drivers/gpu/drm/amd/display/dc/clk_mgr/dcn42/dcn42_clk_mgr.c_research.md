# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c

## Purpose

This file implements the DCN42 display clock manager. It tracks active displays, reads CLKIP clock counters, applies clock updates through SMU and DCCG, manages low-power display idle state, builds and transfers watermark ranges, initializes bandwidth/DPM clock tables from SMU, and exposes normal and FPGA clock-manager callback tables.

## Important APIs and Data Structures

- `clk_mgr_regs_dcn42`, `clk_mgr_shift_dcn42`, and `clk_mgr_mask_dcn42` map DCN42 register access.
- `dcn42_has_active_display()` checks streams and link encoders to decide whether display hardware is active.
- `dcn42_get_clock_freq_from_clkip()` reads CLKIP current-count registers and scales them by `DCN42_CLKIP_REFCLK`.
- `dcn42_update_clocks()` is the main runtime update path for zstate, DTBCLK, DCFCLK, deep-sleep DCFCLK, DISPCLK, DPPCLK, DTOs, and DMUB clock notification.
- `dcn42_get_smu_clocks()` allocates a DPM table, asks SMU to fill it, logs it, and copies firmware clock levels into `bw_params`.
- Watermark helpers include `dcn42_build_watermark_ranges` and `dcn42_notify_wm_ranges`.
- Lifecycle and callback functions include `dcn42_clk_mgr_construct`, `dcn42_clk_mgr_destroy`, `dcn42_init_clocks`, `dcn42_enable_pme_wa`, `dcn42_set_low_power_state`, `dcn42_exit_low_power_state`, and FPGA variants.

## Control Flow

Construction wires the base clock-manager function table, register metadata, SMU hooks, DCCG, default reference clocks, SMU presence/version, BIOS integrated-info values, bandwidth parameters, boot snapshots, spread-spectrum information, and DPM table reads. Initialization resets current clock state, computes DP DTO source clock considering spread spectrum, dumps boot registers, and restores DTB reference state from the snapshot.

`dcn42_update_clocks()` first exits early for `skip_clock_update`, then determines active-display state and normalizes DTBCLK requests. On safe-to-lower passes it can allow zstates, disable DTBCLK, and enter low power if no active display remains. On raising passes it can disallow zstates, enable DTBCLK, and clear display idle optimization. It then applies DCFCLK/deep-sleep DCFCLK, DISPCLK with the DCN35 OTG workaround, DTB reference changes, and DPPCLK changes in safe ordering. Finally it sends a DMUB notify-clocks command.

## Dependencies

The file includes DCN42 headers, DCCG, internal clock-manager types, DCE/DCN helper headers, register helpers, core types, DCN42 SMU helpers, DM helpers, DCN30/DCN31/DCN35 compatibility helpers, DMUB service, link service, logger types, and DCN/CLK register offset and mask headers. It depends on common helpers such as `should_set_clock`, `dce_adjust_dp_ref_freq_for_ss`, `dce_clock_read_ss_info`, `dc_wake_and_execute_dmub_cmd`, `dm_helpers_allocate_gpu_mem`, and `dm_set_dcn_clocks`.

## Integration Points

`dcn42_funcs` plugs the implementation into the display core for DP/DTB reference queries, updates, initialization, PME workaround, watermark notification, low-power state, max-clock query, DISPCLK readback, and SMU presence. The SMU layer provides PMFW version, clock setters, DPM table transfer, watermark transfer, zstate, DTBCLK, and idle optimization messages. DCCG receives DPP DTO updates. DMUB receives clock notifications. BIOS integrated info seeds memory type, channel width, channel count, dentist VCO, and default clock behavior.

## Risks

The file reuses DCN35 workaround code and older DCN helper functions, so cross-generation assumptions matter. DTB DTO update is a no-op despite DTBCLK state management, making platform support dependent on fixed hardware behavior. Watermark notification allocates and frees the table in the same function but leaves the pointer value in the manager structure, so destroy must not double-free stale state unless the pointer/address are cleared elsewhere. Static inspection found apparent source defects: duplicated comments/blocks, a duplicated `for (i = 0; i < NUM_FCLK_DPM_LEVELS; i++)` line in `dcn42_get_smu_clocks()`, and suspicious brace structure in that area. These are important build signals to verify.

## Test and Build Signals

Build validation should compile this file with DCN42 enabled and catch duplicated loop text or brace imbalance. Runtime validation should cover boot clock snapshots, SMU DPM table population, display-on and display-off transitions, DTBCLK enable/disable, zstate changes, DPPCLK lowering and raising order, DMUB notify-clocks delivery, watermark transfer acceptance, FPGA callback behavior if applicable, and low-power idle optimization after all displays turn off.
