# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.c

## Purpose
This file implements the shared DCN 3.5 clock manager, including clock update sequencing, DTB/DPP DTO programming, host-router bandwidth notification for DPIA links, watermark and DPM table handling, low-power/IPS hooks, FPGA fallback callbacks, and DCN35/DCN351 construction support.

## Important APIs/Data Structures
- `dcn35_update_clocks()` updates z-state, DTBCLK, DCFCLK, deep-sleep DCFCLK, DPPCLK, DISPCLK, DTOs, host-router bandwidth, and DMUB clock notifications.
- `dcn35_disable_otg_wa()` protects clock transitions while avoiding HPO/128b132b and active DIG cases.
- `dcn35_notify_host_router_bw()` computes per-host-router bandwidth for USB4/DPIA streams and notifies SMU.
- `dcn35_init_clocks()` initializes clock state, computes DP DTO source clock with SSC adjustment, saves boot registers, and detects DTBCLK enablement.
- `dcn35_clk_mgr_helper_populate_bw_params()` converts PMFW DPM clocks and memory p-states into generic bandwidth parameters.
- `dcn35_notify_wm_ranges()` builds and transfers the SMU watermark table.
- `dcn35_clk_mgr_construct()` allocates GART-backed tables, queries SMU, handles DCN351 DPM translation, populates bandwidth parameters, and configures IPS capability.

## Control Flow
Construction sets register maps for non-DCN351 parts, allocates watermark and DPM buffers, queries SMU version, reads VCO/boot clocks/DPREFCLK/SSC state, chooses DDR5 or LPDDR5 watermark defaults, imports DPM data when p-state is enabled, and adjusts IPS configuration according to PMFW support. Runtime clock updates first normalize DTBCLK requests, handle z-state and power-state transitions, enforce forced minimum DCFCLK, set DCF/deep-sleep clocks, clamp DPPCLK to 100 MHz, guard DISPCLK changes with OTG workarounds, update DTB DTOs, sequence DPP DTO vs DPPCLK changes based on lowering/raising, optionally notify DPIA host-router bandwidth, and send DMUB notify-clocks.

## Dependencies
The file depends on common DC clock helpers, DCN35 SMU wrappers/data, DCE/DCN20/DCN31 helpers, DCCG, DMUB service, link service, core DC types, register helpers, GPU memory helpers, and DC logging. DCN351 construction also depends on a different register map supplied by `dcn351_clk_mgr.c`.

## Integration Points
`dcn35_funcs` plugs into the generic clock-manager interface with update/init, PME workaround, equality, watermark notification, low-power/IPS hooks, and max-clock query. SMU integration covers clocks, z-state, table transfer, host-router bandwidth, low-power exit, IPS support, and DPM import. DCCG receives DPP/DTB DTO updates, and DMCUB receives final clock notifications.

## Risks
The clock update path has many hardware-specific guards; regressions can affect HPO links, virtual streams, DPMS-off cases, or stream changes on reused OTGs. Destroy frees the watermark allocation using `DC_MEM_ALLOC_TYPE_FRAME_BUFFER` even construction allocated it as GART-backed memory, which is a notable consistency risk. DPM parsing assumes valid memory p-state and DCFCLK tables and uses assertions for malformed PMFW data. IPS configuration depends on SMU version thresholds and can change power-gating behavior globally.

## Test/Build Signals
Build coverage needs DCN35 SMU definitions, register-list macros, and shared clock helpers. Runtime signals include correct boot clock logs, successful SMU version and DPM table transfer, plausible bandwidth table entries, successful watermark transfer, host-router bandwidth messages when enabled, stable HPO/DPIA behavior, and correct IPS enable/disable decisions.
