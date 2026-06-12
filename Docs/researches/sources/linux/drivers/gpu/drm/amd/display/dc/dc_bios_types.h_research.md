# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_bios_types.h

## Purpose

`dc_bios_types.h` defines the VBIOS abstraction used by Display Core. It lets DC call either its default internal BIOS parser or an external implementation supplied by Display Manager, using a table of function pointers grouped around connector discovery, board/panel data, clock and encoder programming, power gating, and parser lifetime.

## Important APIs/Data Structures

- `struct dc_vbios_funcs` is the main interface table. It contains query callbacks such as `get_connectors_number`, `get_connector_id`, `get_src_obj`, `get_i2c_info`, `get_hpd_info`, `get_device_tag`, `get_spread_spectrum_info`, `get_embedded_panel_info`, `get_gpio_pin_info`, and `get_encoder_cap_info`.
- The same table exposes command callbacks including `select_crtc_source`, `encoder_control`, `external_encoder_control`, `dac_load_detection`, `transmitter_control`, `enable_crtc`, `adjust_pixel_clock`, `set_pixel_clock`, `set_dce_clock`, `enable_spread_spectrum_on_ppll`, `program_crtc_timing`, `program_display_engine_pll`, and `enable_disp_power_gating`.
- Newer or platform-specific callbacks include `get_board_layout_info`, `pack_data_tables`, `get_atom_dc_golden_table`, `enable_lvtma_control`, `get_soc_bb_info`, `get_disp_connector_caps_info`, `get_lttpr_caps`, `get_lttpr_interop`, and `get_connector_speed_cap_info`.
- `struct bios_registers` names the scratch registers used by BIOS integration.
- `struct dc_bios` stores the function table, raw and local BIOS images, DC context, scratch-register descriptors, integrated info, firmware info, VRAM info, SoC bounding-box info, and golden table.

## Control Flow

This header does not implement executable control flow. Runtime flow is indirect: DC code obtains a `struct dc_bios`, checks or assumes the needed `funcs` callback exists, and calls through the function table with parser-specific parameter structures from `bios_parser_types.h`. Command-style callbacks return `enum bp_result` to indicate BIOS parser/table execution success or failure. The `bios_parser_destroy()` callback owns teardown of a `struct dc_bios **`.

## Dependencies

- Includes `include/bios_parser_types.h`, which supplies `enum bp_result`, graphics object IDs, signal types, BIOS command parameter structs, integrated panel/board/firmware/VRAM/SoC types, and related parser contracts.
- Uses `struct dc_context` by pointer, relying on its declaration from surrounding DC headers.
- Consumers depend on parser implementations to populate `struct dc_bios::funcs` consistently with this table.

## Integration Points

This file is the boundary between Display Core and VBIOS parsing/execution. Link and resource discovery use connector, source-object, I2C, HPD, device tag, board layout, and capability callbacks. Timing and clock programming paths use pixel-clock, CRTC timing, PLL, transmitter, encoder, and spread-spectrum callbacks. Power and panel paths use CRTC enable, display-engine power gating, LVTMA control, embedded panel info, and scratch critical-state helpers.

The `vbios_override` field in `struct dc_init_data` from `dc.h` can supply an external implementation of this interface, which is useful for diagnostics or FPGA-style environments.

## Risks

- The interface is a large function-pointer contract. Missing callbacks can cause null dereferences if call sites do not guard them.
- Many callbacks accept output pointers; implementations must fully initialize outputs on success and preserve clear failure semantics through `enum bp_result`.
- Parser and caller must agree on ownership of `bios`, `bios_local_image`, integrated info, and cached table pointers.
- BIOS table formats vary by platform and firmware revision, so stale parser implementations can misreport connector, clock, or capability data.
- `bios_parser_destroy()` takes a double pointer; incorrect implementations can leak or leave dangling references.

## Test/Build Signals

Build coverage comes from compiling BIOS parser implementations and DC callers against this header and `bios_parser_types.h`. Useful tests should mock `dc_vbios_funcs` to verify DC call sites handle success, parser failure, unsupported callbacks, and output initialization. Platform bring-up should validate connector enumeration, I2C/HPD mapping, encoder/transmitter programming, panel info, LTTPr caps, golden-table data, and power-gating commands against known VBIOS tables.
