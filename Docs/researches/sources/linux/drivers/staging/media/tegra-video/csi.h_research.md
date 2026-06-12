# Research: sources/linux/drivers/staging/media/tegra-video/csi.h

## Purpose
Defines Tegra CSI topology constants, channel state, TPG frame-rate metadata, SoC operation tables, and the CSI device container used by common and SoC-specific code.

## Important APIs/Data Structures
`struct tegra_csi_channel` represents one CSI stream with pads, lane/gang configuration, format, TPG timing, MIPI device, and pixel rate. `struct tegra_csi_ops` supplies SoC hooks for start, stop, and error recovery. `struct tegra_csi_soc` carries ops, MIPI ops, clock names, max channels, and TPG timing table. `struct tegra_csi` stores device, host1x client, MMIO, clocks, regulator, ops, and channel list.

## Control Flow
The header has no executable flow. It defines how common code allocates channels and then calls SoC-specific ops during stream-on/off and recovery. Helper inline functions convert from host1x client or subdev to CSI containers.

## Dependencies
Depends on media entity, V4L2 async/subdev, host1x, clock/regulator users through containing code, and Tegra MIPI ops referenced by the SoC structure.

## Integration Points
Included by `csi.c`, `vi.h`, and SoC backend files. It is the contract that lets `tegra20.c` and `tegra210.c` provide compatible CSI hardware implementations to the common CSI framework.

## Risks
Constants such as `CSI_PORTS_PER_BRICK`, `CSI_LANES_PER_BRICK`, and `GANG_PORTS_MAX` encode hardware limits and are used for array sizing. Mismatched channel lane/gang calculations can overrun fixed arrays or program the wrong ports.

## Test/Build Signals
Build signals include unresolved SoC symbols if architecture guards and Makefile selections disagree. Runtime signals are correct media pad creation, CSI stream setup, and recovery behavior through the declared ops.
