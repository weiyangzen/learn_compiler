# Research: sources/linux/drivers/gpu/drm/radeon/smu7_fusion.h

## Purpose

`smu7_fusion.h` defines the packed SMU7 firmware table ABI for fusion/APU-style devices. It describes graphics, GIO/LCLK, UVD, external clocks, ACPI, northbridge DPM, state summary, and DPM table records where voltage and power policy center on VDDNB and integrated-platform behavior.

## Important APIs/Data Structures

- Fusion constants set DTE dimensions for five sources, three sinks, two CPU thermal elements, one GPU thermal element, and two non-thermal elements.
- `SMU7_SoftRegisters` holds firmware soft registers for timers, features, handshakes, display PHY configuration, enabled-level masks, logging buffers, and ULV thresholds.
- `SMU7_Fusion_GraphicsLevel` defines SCLK, VDDNB, VID offset, activity threshold, GNB slow/force NB P-state flags, deep-sleep divider, display watermark, and throttle flags.
- `SMU7_Fusion_GIOLevel` defines LCLK/GIO DPM levels, voltage, residency counters, activity thresholds, throttle flags, and bypass controls.
- `SMU7_Fusion_UvdLevel`, `SMU7_Fusion_ExtClkLevel`, and `SMU7_Fusion_ACPILevel` describe media/external clocks and ACPI fallback state.
- `SMU7_Fusion_NbDpm` captures northbridge DPM policy such as high/low NB P-states, skip flags, PSI1 enablement, polling, and hysteresis.
- `SMU7_Fusion_DpmTable` and `SMU7_Fusion_GIODpmTable` are the main firmware tables for graphics/media and GIO policy.

## Control Flow

This header only defines firmware-facing data. Runtime DPM code populates these tables from platform and BIOS information, uploads them to SMU firmware, and firmware uses the entries to arbitrate graphics, GIO, media, and external clock transitions. Separate GIO table data allows LCLK policy to be controlled and monitored independently from the main graphics DPM table.

## Dependencies

The file includes `smu7.h` for common limits and `SMU7_PIDController`. It depends on fixed SMU count constants and packed ABI layout. Consumers supply SMU table upload, byte-order conversion, and firmware message sequencing.

## Integration Points

- Fusion/APU DPM table builders use `SMU7_Fusion_DpmTable` for graphics, media, ACPI, logging, and thermal thresholds.
- GIO/LCLK DPM code uses `SMU7_Fusion_GIODpmTable` to configure target/current GIO states and thermal throttle behavior.
- UVD, VCE, ACP, and SAMU clock-management paths consume the media/external clock level arrays.
- Northbridge and display policy integrates through GNB slow, force NB PS1, display watermark, VDDNB, and NB DPM fields.

## Risks

- `SMU7_SoftRegisters` has the same typedef name as the discrete header but a different layout; mixed inclusion can cause type conflicts or wrong ABI assumptions.
- Integrated-platform policy fields such as GNB slow and force NB PS1 affect both graphics performance and platform power, so incorrect population can produce throttling or instability.
- Table sizes are fixed by firmware constants; callers must clamp level counts and maintain packed alignment.
- Firmware byte order and units are not encoded in the C type system.

## Test/Build Signals

- Compile coverage catches missing fields and name conflicts in fusion SMU7 users.
- Runtime signals include successful SMU table upload, graphics/GIO state changes, media clock changes, NB P-state behavior, and thermal throttling.
- Incorrect GIO state reporting, display watermark issues, or platform throttling anomalies suggest table-population or ABI problems.
