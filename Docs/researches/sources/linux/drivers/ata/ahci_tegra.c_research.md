# Research: sources/linux/drivers/ata/ahci_tegra.c

## Purpose
`ahci_tegra.c` is the NVIDIA Tegra AHCI platform driver for Tegra124, Tegra210, and Tegra186. It owns nearly the full controller bring-up: regulators, powergates, reset lines, SATA IPFS register programming, PHY calibration/backdoor capability tuning, and SoC-specific quirks such as disabling DevSlp advertisement.

## Important APIs/Data Structures
- `struct tegra_ahci_soc`: per-SoC description of supplies, DevSlp support, OOB reset presence, optional init ops, and register encoding differences.
- `struct tegra_ahci_priv`: stores mapped SATA/AUX register blocks, resets, bulk supplies, the SATA clock, and SoC description.
- `tegra124_ahci_init()`: reads a fuse and programs pad calibration into PHY control registers.
- Power lifecycle helpers: `tegra_ahci_power_on()`, `tegra_ahci_power_off()`.
- `tegra_ahci_controller_init()`: the main controller programming sequence.
- `tegra_ahci_handle_quirks()`: clears DevSlp support advertising in AUX registers when the SoC does not support it.

## Control Flow
Probe gets generic AHCI resources, allocates `tegra_ahci_priv`, maps the SATA config-space and optional AUX register ranges, acquires reset lines, SATA clock, and regulator supplies, and then runs `tegra_ahci_controller_init()`. That routine powers on the controller, sets up FPCI BAR5 access, enables the SATA IP block, applies electrical link-stability settings, tweaks SQUELCH and COMWAKE timing, optionally runs SoC-specific calibration (`tegra124_ahci_init()`), programs PCI-class-code backdoor registers, enables LPM-related capability bits, configures second-level clock gating, applies DevSlp advertisement quirks, unmasks interrupts, and returns to probe for final `ahci_platform_init_host()` activation.

There is no suspend/resume implementation in this file; comments explicitly say LP0 suspend is not implemented. Host stop calls `tegra_ahci_controller_deinit()`, which tears down the full power stack.

## Dependencies
- Generic AHCI platform resource helper only for the base host resource acquisition; most power sequencing is custom.
- Tegra-specific powergate and fuse APIs.
- Linux regulator bulk API, reset-controller API, and platform MMIO mapping.

## Integration Points
- Uses `hpriv->plat_data` for the Tegra-private state and overrides `.host_stop` via custom port ops.
- Relies on the generic AHCI activation path only after extensive Tegra-specific register programming is complete.
- SoC data from the OF match table is central: supply names, presence of `sata-oob` reset, and encoding of the NVOOB comma counter differ by generation.

## Risks
- This driver manually programs many undocumented or backdoor registers; ordering and values are tightly hardware-specific.
- Power sequencing spans regulators, powergates, three reset domains, clocks, and generic AHCI resources; failures are likely to be catastrophic rather than partial.
- Missing LP0 suspend support means platforms depending on deeper suspend states need other solutions.
- DevSlp capability is explicitly rewritten in hardware-visible registers, so any mismatch between SoC data and hardware can misadvertise power-management support.

## Test/Build Signals
- Registration signals are `module_platform_driver(tegra_ahci_driver)` and `tegra_ahci_of_match[]`.
- There are no PM ops registered; that omission is intentional and visible in the file.
- Runtime signals include successful controller power-on, register programming without timeout/failure, and stable host activation on the selected Tegra SoC generation.
