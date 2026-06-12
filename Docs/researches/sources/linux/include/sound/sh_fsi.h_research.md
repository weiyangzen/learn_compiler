# Research: sources/linux/include/sound/sh_fsi.h

## Purpose
This header provides platform configuration for the Renesas/SuperH FIFO-attached Serial Interface audio block used on SH7724-style systems.

## Important APIs and Data Structures
Flags include `SH_FSI_FMT_SPDIF`, `SH_FSI_ENABLE_STREAM_MODE`, and `SH_FSI_CLK_CPG`. `struct sh_fsi_port_info` records per-port flags plus transmit and receive IDs. `struct sh_fsi_platform_info` carries port A and port B descriptions.

## Control Flow
Platform code fills `sh_fsi_platform_info` with port capabilities and IDs. The FSI driver consumes those fields during probe and stream setup to decide whether a port uses S/PDIF, stream mode, and CPG clock handling.

## Dependencies
The header includes Linux clock support and ASoC core definitions, reflecting that the consuming driver participates in ASoC and may manage SoC clocks.

## Integration Points
It connects static board/platform data with the FSI ASoC driver. The per-port model lets one platform describe independent settings for FSI port A and port B.

## Risks
Incorrect flags can select the wrong wire format or clocking path, causing silent audio failure or mismatched HDMI/S/PDIF behavior. TX/RX IDs must match platform routing. There is no inline validation for incompatible flag combinations.

## Test and Build Signals
Build signals include FSI ASoC drivers compiling for SuperH/Renesas platforms. Runtime signals include correct probe of both ports, working playback/capture IDs, valid clock selection, and successful S/PDIF or stream-mode operation when the corresponding flags are set.
