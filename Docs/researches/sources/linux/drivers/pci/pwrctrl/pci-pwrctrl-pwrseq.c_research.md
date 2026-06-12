# Research: sources/linux/drivers/pci/pwrctrl/pci-pwrctrl-pwrseq.c

## Purpose

This file implements a PCI pwrctrl provider that wraps the generic power sequencing framework for specific PCI endpoints. It is currently tailored to Qualcomm WCN Wi-Fi devices that need a pwrseq target before PCI enumeration can discover or bind the actual PCI function.

## Important APIs and Data Structures

- `struct pwrseq_pwrctrl` embeds `struct pci_pwrctrl` and stores a `struct pwrseq_desc`.
- `struct pwrseq_pwrctrl_pdata` provides a pwrseq target name and an optional device validator.
- `pwrseq_pwrctrl_qcm_wcn_validate_device()` rejects older incomplete WCN devicetree nodes without `vddaon-supply`.
- `pwrseq_pwrctrl_power_on()` and `pwrseq_pwrctrl_power_off()` delegate to `pwrseq_power_on()` and `pwrseq_power_off()`.
- `pwrseq_pwrctrl_probe()` binds match data, obtains the pwrseq descriptor, initializes pwrctrl, and registers readiness.

## Control Flow

Probe obtains match data from the OF match table and requires a non-null target. If a validator exists, it runs before allocating context or requesting the pwrseq handle. For Qualcomm WCN data, the validator avoids binding to legacy nodes that would otherwise defer forever because they lack the required PMU regulator supply. After allocation, probe gets the named pwrseq target, installs callbacks, initializes `struct pci_pwrctrl`, and registers the provider through the managed ready helper.

Power-on and power-off are thin wrappers: the pwrctrl core calls into this driver, and the driver calls the power sequencing consumer API on the stored descriptor.

## Dependencies

The driver depends on platform devices, OF match data, device properties, power sequencing consumers, and pwrctrl core exports. Kconfig selects `POWER_SEQUENCING` and `PCI_PWRCTRL` when `PCI_PWRCTRL_PWRSEQ` is enabled.

## Integration Points

The pwrctrl core creates platform devices for matching PCI endpoint nodes. This driver provides the pwrseq-backed power callbacks that host-controller enumeration can invoke before scanning. The OF match table covers Qualcomm PCI IDs `pci17cb,1101`, `pci17cb,1103`, and `pci17cb,1107`, all using target `wlan`.

## Risks

Correct behavior depends on devicetree nodes including the expected supply and pwrseq provider wiring. The validator is device-family-specific; adding new match entries without correct pdata may cause `-EINVAL` or incorrect pwrseq target selection. Because pwrseq handles are acquired during probe, missing providers produce deferred probe or probe failure before PCI enumeration can proceed.

## Test and Build Signals

Build signals require `CONFIG_PCI_PWRCTRL_PWRSEQ` and the power sequencing framework. Runtime signals include platform-driver binding to matched PCI endpoint OF nodes and successful readiness registration. Tests should cover valid WCN nodes, legacy nodes missing `vddaon-supply`, missing pwrseq providers, pwrseq power-on/off error propagation, and OF match entries with invalid or absent pdata.
