# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bios.c

## Purpose

`intel_bios.c` parses Intel Video BIOS Table data for the i915 display driver. It locates a VBT from firmware override, ACPI OpRegion, SPI flash, or PCI ROM; validates and copies selected BIOS Data Blocks; derives display defaults, panel capabilities, backlight configuration, MIPI sequences, DSC settings, and encoder/port metadata; and exposes query helpers used by connector and encoder initialization.

## Important APIs and Data Structures

- `struct intel_bios_encoder_data` wraps a parsed `child_device_config`, optional DSC compression entry, owning `intel_display`, and list node.
- `struct bdb_block_entry` stores copied BDB blocks in `display->vbt.bdb_blocks`.
- `bdb_blocks[]` lists the BDB sections this parser cares about and their minimum sizes.
- LFP helpers validate, fix up, or generate `BDB_LFP_DATA_PTRS` so panel DTD/PNP/name tables can be addressed safely.
- Public lifecycle APIs are `intel_bios_init()`, `intel_bios_init_panel_early()`, `intel_bios_init_panel_late()`, `intel_bios_driver_remove()`, and `intel_bios_fini_panel()`.
- Public query APIs include VBT validation, TV/LVDS/port/DSI presence, encoder lookup/iteration, encoder support predicates, DP/HDMI limits and pins, AUX channel mapping, lane/hpd flags, and DSC parameter retrieval.
- Debugfs export is registered by `intel_bios_debugfs_register()` as `i915_vbt`.

## Control Flow

`intel_bios_init()` initializes VBT lists, applies defaults, finds a VBT, validates it, records the BDB version, copies selected blocks with `init_bdb_blocks()`, and parses general features, child device definitions, driver features, and compression parameters. If no VBT exists, it generates missing defaults for DDI-capable non-Type-C ports. It then parses SDVO mappings and DDI port data from either real or generated child devices.

Panel initialization is split into early and late entry points that call `intel_bios_init_panel()`. That function chooses a panel type from OpRegion, VBT, EDID PNP ID, or fallback, initializes panel defaults, and then parses panel options, generic DTD or LFP data, backlight data, SDVO LVDS data, driver/power conservation features, eDP link/PPS data, PSR, MIPI config, and MIPI sequences. Late initialization can use EDID to disambiguate panel type when VBT uses the `0xff` marker.

MIPI sequence parsing finds the panel-specific sequence block, copies it, walks each sequence by version-specific element format, stores pointers by sequence ID, and applies platform fixups for broken or legacy sequence layout. Encoder data parsing maps VBT DVO ports to driver ports, sanitizes known invalid combinations, maps DDC/AUX pins through platform-specific tables, and exposes support predicates for HDMI, DP, eDP, DSI, Type-C USB, TBT, LSPCON, DP dual-mode, and dedicated external ports.

## Dependencies

The file depends on Linux firmware and debugfs APIs, DRM DP/DSC/EDID/fixed helpers, i915 display core/types/runtime PM utilities, GMBUS pin validation, ROM access helpers, and VDSC slice helpers. It defines `_INTEL_BIOS_PRIVATE` before including `intel_vbt_defs.h`, so it directly consumes private VBT structure layouts. It also relies on OpRegion helpers, platform/PCH/display-version predicates, and list allocation helpers.

## Integration Points

- Driver load calls `intel_bios_init()` before connector/encoder setup needs VBT-derived data.
- Panel code calls early/late panel initialization and final cleanup.
- Encoder setup uses port presence and `intel_bios_encoder_data_lookup()` plus the support, DDC, AUX, boost, link-rate, lane-count, and HPD helpers.
- Backlight setup consumes `panel->vbt.backlight` fields populated by `parse_lfp_backlight()`.
- eDP, PSR, DRRS, VRR, PPS, and DSC code consume fields in `panel->vbt` and `devdata->dsc`.
- Debugfs can re-fetch and dump the raw VBT for diagnostics.

## Risks

VBT data is firmware-provided and often malformed, so bounds checks, block-size checks, and version gates are critical. The LFP pointer fixup/generation path is especially sensitive because later panel parsing indexes sixteen table entries. Child device sizes vary by VBT version; the code logs unexpected sizes but continues when the legacy minimum is present. Platform-specific DVO/DDC/AUX mappings encode many exceptions and can misroute connectors if broadened carelessly. MIPI sequence parsing stores pointers into one copied buffer, so cleanup and fixup ownership must remain consistent. Several defaults intentionally mimic Windows behavior or historical i915 behavior, so changing them may regress real machines without obvious build failures.

## Test and Build Signals

Build signals include successful compilation with private VBT definitions, ROM helpers, OpRegion helpers, and debugfs. Runtime signals are DRM KMS logs for VBT source, BDB version, discovered blocks, child devices, selected panel type, parsed panel modes, backlight values, DDI port data, and malformed block warnings. Useful tests include no-VBT fallback boot, firmware-override VBT loading, OpRegion/PCI ROM VBT discovery, eDP panel type selection with and without EDID, DSI MIPI sequence parsing, DSC-enabled DSI/eDP paths, multiple DDI ports across PCH generations, and debugfs `i915_vbt` readout.
