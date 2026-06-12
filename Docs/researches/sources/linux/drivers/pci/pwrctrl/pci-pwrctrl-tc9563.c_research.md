# Research: sources/linux/drivers/pci/pwrctrl/pci-pwrctrl-tc9563.c

## Purpose

This file implements a PCI power-control provider for the Toshiba TC9563 PCIe switch. It enables switch rails, controls reset GPIOs, creates an I2C client for switch register access, programs port-specific electrical and ASPM timing settings, optionally disables downstream ports, and registers the switch as ready for PCI enumeration.

## Important APIs and Data Structures

- `struct tc9563_pwrctrl` embeds `struct pci_pwrctrl`, six regulator supplies, per-port config, reset GPIO, I2C adapter, and dummy I2C client.
- `enum tc9563_pwrctrl_ports` identifies the upstream port, three downstream ports, embedded Ethernet, and array size.
- `struct tc9563_pwrctrl_cfg` stores L0s/L1 delay, TX amplitude, N_FTS values, DFE disable, and port-disable state.
- `struct tc9563_pwrctrl_reg_setting` describes register/value write sequences.
- I2C helpers read and write 24-bit big-endian register addresses with little-endian 32-bit values.
- Provider callbacks are `tc9563_pwrctrl_power_on()` and `tc9563_pwrctrl_power_off()`.

## Control Flow

Probe reads `i2c-parent` to locate the I2C adapter and switch address, creates a dummy I2C client, obtains six named regulators, obtains the `resx` GPIO asserted high, initializes pwrctrl data, parses the upstream node and child nodes into per-port config, installs callbacks, and registers readiness with the pwrctrl core. Parsing marks unavailable nodes for port disable and reads optional properties for ASPM entry delays, Toshiba TX amplitude, N_FTS, and DFE disable.

Power-on enables all supplies, deasserts the external reset GPIO, waits for oscillator stabilization, asserts internal reset over I2C, and iterates every port. For each port it may run a downstream-port power-off sequence, program L0s/L1 delays, set TX amplitude for supported ports, set N_FTS values, and disable DFE. It then deasserts internal reset. Any error jumps to `power_off`, which asserts reset and disables supplies. Remove also powers off, unregisters the dummy I2C device, and drops the adapter reference.

## Dependencies

The driver depends on I2C, OF/platform devices, regulators, GPIO descriptors, bitfield helpers, unaligned endian helpers, delay helpers, and pwrctrl core exports. It includes `../pci.h` for PCI internals and is selected by `PCI_PWRCTRL_TC9563`, which depends on `I2C`.

## Integration Points

The pwrctrl core creates the platform device for compatible `pci1179,0623` nodes and calls this driver's callbacks during host-controller power sequencing. Devicetree properties provide both topology and per-port tuning. The switch register programming occurs before PCI enumeration so downstream devices and the embedded Ethernet endpoint can appear in the PCI scan.

## Risks

The port parsing logic increments an enum while walking child nodes and assumes the devicetree child order maps exactly to DSP1, DSP2, DSP3, and embedded Ethernet; extra or reordered nodes could index outside the intended config array. `tc9563_pwrctrl_disable_port()` uses the DSP2 sequence for any disabled port other than DSP1, which may be wrong if DSP3 or Ethernet nodes are disabled. I2C transfer helpers return raw negative errors but may return zero or unexpected short-transfer values depending on adapter behavior. Resource cleanup is manual for the dummy I2C client and adapter reference, so every probe failure path must keep that pairing correct.

## Test and Build Signals

Build signals require `CONFIG_PCI_PWRCTRL_TC9563`, `CONFIG_I2C`, regulators, GPIO, OF, and PCI pwrctrl core. Runtime signals include successful asynchronous platform-driver probe, regulator enablement, reset GPIO transitions, I2C register writes, and eventual PCI enumeration behind the switch. Tests should cover missing or deferred I2C adapter, invalid `i2c-parent`, regulator/GPIO failures, per-port DT property parsing, disabled-port sequences, I2C read/write failures in each programming stage, and remove-path cleanup.
