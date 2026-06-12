# Research: sources/linux/drivers/gpu/drm/radeon/radeon_atombios.c

## Purpose

This file is the radeon driver's main AtomBIOS integration layer. It parses AtomBIOS data tables to discover display connectors, encoders, GPIO/I2C/HPD routing, PLL limits, spread-spectrum data, LVDS/TV/DAC details, power states, voltage objects, VRAM timing metadata, and scratch-register state. It also invokes AtomBIOS command tables for clock, voltage, memory-timing, and clock-gating operations.

## Important APIs/Data Structures

- Connector discovery APIs include `radeon_atombios_i2c_init()`, `radeon_atombios_lookup_gpio()`, `radeon_get_atom_connector_info_from_object_table()`, and `radeon_get_atom_connector_info_from_supported_devices_table()`.
- Clock and display timing readers include `radeon_atom_get_clock_info()`, `radeon_atombios_get_tmds_info()`, `radeon_atombios_get_ppll_ss_info()`, `radeon_atombios_get_asic_ss_info()`, `radeon_atombios_get_lvds_info()`, `radeon_atom_get_tv_timings()`, and `radeon_atombios_get_tv_info()`.
- Power and voltage APIs include `radeon_atombios_get_power_modes()`, `radeon_atom_set_voltage()`, `radeon_atom_get_max_vddc()`, leakage-voltage helpers, voltage-object lookup helpers, `radeon_atom_get_voltage_table()`, and `radeon_atombios_get_default_voltages()`.
- Memory and PLL command helpers include `radeon_atom_get_clock_dividers()`, `radeon_atom_get_memory_pll_dividers()`, `radeon_atom_get_memory_info()`, `radeon_atom_get_mclk_range_table()`, and `radeon_atom_init_mc_reg_table()`.
- Important local unions mirror multiple AtomBIOS table revisions: `union firmware_info`, `union igp_info`, `union power_info`, `union pplib_clock_info`, `union voltage_object_info`, and `union vram_info`.
- Scratch-register helpers include `radeon_atom_initialize_bios_scratch_regs()`, save/restore helpers, `radeon_atom_output_lock()`, and connector/encoder DPMS/CRTC scratch update functions.

## Control Flow

- GPIO and I2C setup starts by parsing `GPIO_I2C_Info` and `GPIO_Pin_LUT`, applying board-specific quirks, converting AtomBIOS register indices/shifts into `radeon_i2c_bus_rec` and `radeon_gpio_rec`, and creating radeon I2C buses.
- Modern connector enumeration parses the `Object_Header` display path table. For each path whose device tag is supported, it maps Atom object IDs to DRM connector types, records encoders and routers, extracts I2C and HPD records, applies PCI-ID quirks, calls `radeon_add_atom_connector()`, and finally links encoders to connectors.
- Older connector enumeration parses `SupportedDevicesInfo`, builds temporary `bios_connector` entries, merges shared analog/digital entries into DVI-I where the DDC line matches, adds atom or legacy encoders, then emits connectors and links them.
- Clock setup reads `FirmwareInfo` and integrated-system info to populate PPLL/SPLL/MPLL/DCPLL reference clocks, limits, default SCLK/MCLK/DISPCLK, max pixel clock, firmware flags, and DCE-specific VCO defaults.
- Power-mode setup dispatches by `PowerPlayInfo` table format. Revisions 1-3 use single-clock entries; PPLIB revisions 4-6 use non-clock and clock arrays, per-family clock-info layouts, thermal-controller records, default-state classification, and fallback default state creation.
- Atom command helpers first parse command-table headers, select parameter layouts by command revision, execute tables with `atom_execute_table()`, then translate returned packed Atom fields into driver structs.
- Scratch-register updates read the family-specific BIOS scratch register block, set or clear device-active, requested-output, DPMS, CRTC, critical-state, and display-switch bits, then write the registers back.

## Dependencies

- Depends on the AtomBIOS parser/executor from `atom.h` and `atom-bits.h`, including `atom_parse_data_header()`, `atom_parse_cmd_header()`, `atom_execute_table()`, and `GetIndexIntoMasterTable()`.
- Consumes radeon core structs and helpers from `radeon.h`, `radeon_asic.h`, and legacy encoder support from `radeon_legacy_encoders.h`.
- Integrates with DRM connector, encoder, mode, and EDID APIs such as `drm_mode_set_crtcinfo()`, `drm_edid_alloc()`, and DRM connector type constants.
- Uses register macros through the radeon core (`RREG32`, `WREG32`) and ASIC family predicates such as `ASIC_IS_DCE4()`, `ASIC_IS_DCE6()`, and `ASIC_IS_AVIVO()`.
- Uses Linux allocation, I2C board registration, endian conversion, PCI identity, and kernel logging facilities.

## Integration Points

- Mode-setting initialization depends on this file to create I2C buses, identify connector topology, and seed encoder/connector linkage before normal DRM probing and hotplug handling.
- Power management consumes parsed `rdev->pm.power_state`, thermal-controller, fan, voltage, and current-clock fields.
- Display and audio paths depend on default display clock, VCO, spread-spectrum, LVDS native mode, TV timings, and scratch-register state.
- ASIC-specific code calls the Atom command wrappers to compute PLL dividers, change engine/memory clocks, update memory timings, program voltage, and control clock gating.
- BIOS quirks in this file directly affect user-visible connector presence and connector type on specific PCI subsystem IDs.

## Risks

- AtomBIOS table parsing is highly version-sensitive. Many structures are selected by firmware and content revision, so incorrect size, offset, or endian handling can misparse firmware data and corrupt driver state.
- The file contains board-specific quirks and fallback assumptions. Removing or generalizing them can regress real hardware with inaccurate VBIOS connector tables.
- Power and voltage paths are safety-critical. Wrong voltage-object lookup, leakage mapping, or default-state patching can produce unstable clocks or unsafe voltage programming.
- Command-table wrappers share packed unions across input and output layouts; using the wrong revision branch can read stale or differently interpreted fields.
- Scratch-register updates coordinate with firmware and display switching. Wrong bit handling can leave firmware believing a connector, CRTC, or DPMS state differs from the driver state.
- Several parsing loops walk variable-length BIOS records and trust table-local sizes. Missing bounds checks or bad record-size handling would be high risk when firmware is malformed.

## Test/Build Signals

- Build signal: this file must compile with the AtomBIOS table definitions, DRM mode headers, and all referenced ASIC register macros for the configured radeon families.
- Probe signal: successful radeon device initialization should log AtomBIOS clock/connector information and expose expected connectors through DRM/KMS.
- Runtime signal: hotplug, DDC/AUX, LVDS native mode selection, TV mode setup, and display DPMS exercise the connector and scratch-register paths.
- Power-management signal: DPM/profile initialization should populate at least one valid default power state and reasonable default SCLK/MCLK values.
- Hardware regression signal: failures often appear as missing connectors, wrong HDMI/DVI/VGA classification, failed EDID reads, unstable clock changes, voltage errors, or display switch firmware conflicts.
