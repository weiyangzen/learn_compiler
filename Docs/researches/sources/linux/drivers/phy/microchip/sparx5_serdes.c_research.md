# Research: sources/linux/drivers/phy/microchip/sparx5_serdes.c

## Purpose
`sparx5_serdes.c` implements the Microchip Sparx5 and LAN969X SerDes generic PHY provider. It configures 6G, 10G, and 25G SerDes lanes for Ethernet modes including 1000BASE-X, 2500BASE-X, SGMII, QSGMII, 10GBASE-R/SFI-style operation, and 100BASE-FX handling through speed/mode mapping.

## Important APIs and Data Structures
- Preset tables `media_presets_25g`, `mode_presets_25g`, `media_presets_10g`, and `mode_presets_10g` define analog/equalization and mode-specific values.
- Large parameter structs `sparx5_sd25g28_params` and `sparx5_sd10g28_params` collect all register values to apply to 25G and 6G/10G lane families.
- `sparx5_serdes_private` stores the device, target register bases, all PHYs, core clock, and match data.
- `sparx5_serdes_macro` stores per-lane state: SerDes index, type, translated index within a target block, selected mode, port interface, speed, and media.
- Match data separates Sparx5 and LAN969X behavior through target type, constants, register maps, target sizes, type assignment, and CMU lookup callbacks.
- Generic PHY operations are power-on/off, set-mode, set-media, set-speed, reset, and validate.

## Control Flow
- Probe obtains match data, records the target-size table, reads the core clock, maps one MMIO resource, populates per-target register base pointers from the active SoC iomap, creates each PHY, powers it off by default, optionally powers off all Sparx5 CMUs, and registers an OF provider.
- OF xlate expects one cell: the SerDes index. It searches created PHYs by `macro->sidx` and returns the matching PHY.
- `set_speed()` validates hardware speed limits for Sparx5 lane ranges, stores the new speed, and reconfigures if the lane is already in a mode.
- `set_mode()` accepts Ethernet submodes listed in the switch statement, stores the requested port mode, calls `sparx5_serdes_config()`, and returns success for supported values.
- `sparx5_serdes_config()` maps interface mode and speed to an internal SerDes mode, applies 100BASE-FX core clock handling when needed, and dispatches to either `sparx5_sd25g28_config()` or `sparx5_sd10g28_config()`.
- 25G configuration selects media and mode presets, derives params, optionally toggles reset, writes many CMU/lane fields, waits for CDR/PMA settling, checks PLL loss-of-lock and PMA reset status, then releases serializer/deserializer reset.
- 6G/10G configuration selects presets, computes CMU selection, configures the shared CMU unless skipped, writes lane fields, handles 100BASE-FX misc bits, checks PMA reset done, and releases serializer/deserializer reset.
- Power save toggles TX driver power-down and quiet mode fields for 25G or 6G/10G lanes.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, platform device, OF, clock framework, MMIO, netdevice speed constants, and module support.
- This file includes `sparx5_serdes.h`, which in turn provides shared structs, target enums, register helpers, and the generated-style register definitions header.
- The driver depends on compatible-specific match data for `microchip,sparx5-serdes` and `microchip,lan9691-serdes`.

## Integration Points
- Ethernet switch/MAC clients obtain PHYs by SerDes index and use generic PHY operations to set speed, media, interface mode, power, reset, and validation.
- Media selection affects equalization and TX tap presets for default, SR, and DAC media.
- The core clock only affects explicit 100BASE-FX configuration for Sparx5; LAN969X skips that clock programming path.
- CMU maps connect 6G/10G modes and SerDes indexes to specific CMU instances, with separate maps for Sparx5 and LAN969X.

## Risks
- The file contains extensive fixed analog presets and register sequences. Changes can have mode-specific regressions that only appear at certain speeds or media.
- `sparx5_serdes_set_mode()` ignores the return value from `sparx5_serdes_config()` and returns zero for supported submodes, which can hide configuration failures from callers.
- Reset configuration for 6G/10G sets `skip_cmu_cfg = reset`, causing the apply function to return early when reset is requested; this behavior is subtle and important to preserve or revisit carefully.
- The global `tsize` pointer is assigned from match data at probe; multi-device assumptions should be checked if different SoC variants coexist.
- Speed must be set before validation passes, and some modes derive behavior from speed rather than interface alone.
- Hardware range checks differ by target: Sparx5 enforces lane-index speed limits, while LAN969X type assignment treats all lanes as 10G.

## Test and Build Signals
- Built when `CONFIG_PHY_SPARX5_SERDES` selects `sparx5_serdes.o`.
- Compile coverage needs generic PHY, OF, MMIO, clock support, netdevice speed constants, and the Sparx5 register/header definitions.
- Probe tests should cover missing OF/platform data, missing match data, invalid/missing core clock, missing MMIO resource, register map population, PHY creation, and CMU power-down.
- Runtime tests should cover OF xlate by SerDes index, each accepted interface mode, speed changes before and after mode selection, media changes, reset, validate failures, power-on/off quiet mode, and both compatible match data paths.
- Hardware validation should check CMU PLL lock, 25G PLL/PMA reset status, 10G PMA reset status, link stability for default/SR/DAC media presets, and 100BASE-FX clock behavior.
