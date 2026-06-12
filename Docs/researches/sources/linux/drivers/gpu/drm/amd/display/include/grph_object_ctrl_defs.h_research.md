# Research: sources/linux/drivers/gpu/drm/amd/display/include/grph_object_ctrl_defs.h

## Purpose
Defines shared graphics-object control data exchanged between BIOS parser, ASIC control, and display components. The contents model firmware-derived display topology, timing, clock, spread-spectrum, transmitter, panel, and integrated-info records.

## Important APIs/data structures
Important types include `device_id`, I2C and HPD info structures, `device_timing`, `embedded_panel_info`, `dc_firmware_info`, `dc_vram_info`, `spread_spectrum_info`, encoder capability flags, DDI channel mapping, transmitter configuration, external HDMI settings, eDP info, and the large `integrated_info` BIOS data structure.

## Control flow
There is no function control flow. Consumers populate these structures from ATOM BIOS or firmware tables and pass them to display logic that programs clocks, connectors, transmitters, panels, and external chips.

## Dependencies
Includes `grph_object_defs.h`, which supplies object IDs and transmitter enums. It relies on fixed-width integer and boolean types from the wider DC include environment.

## Integration points
BIOS parser output, connector discovery, clock source setup, panel power/backlight handling, DDI lane mapping, DP/HDMI spread spectrum, and external display path configuration all depend on these layouts.

## Risks
These structures mirror firmware contracts; layout or unit mistakes can break hardware programming. Many fields encode units in comments, such as KHz, 10 Hz, 0.01 percent, or 4 ms steps. The large `integrated_info` structure mixes versioned fields, so consumers must know which BIOS revision populated which members.

## Test/build signals
Build signals are mostly type compatibility with BIOS parser and hardware programming code. Runtime signals include correct connector enumeration, panel timing/backlight values, clock limits, spread-spectrum setup, lane mapping, and external HDMI register programming.
