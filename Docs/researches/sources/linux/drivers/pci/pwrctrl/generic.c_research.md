# Research: sources/linux/drivers/pci/pwrctrl/generic.c

## Purpose

This file implements a generic PCI power-control provider for PCI slots and endpoints. It can either delegate to a named power sequencer or directly control all regulators and an optional clock described by the node.

## Important APIs and Data Structures

- `struct slot_pwrctrl` wraps `struct pci_pwrctrl` with regulator bulk data, supply count, optional clock, and optional `struct pwrseq_desc`.
- `slot_pwrctrl_power_on()` powers the slot through pwrseq when present, otherwise enables regulators and prepares/enables the optional clock.
- `slot_pwrctrl_power_off()` reverses power through pwrseq or direct regulator/clock operations.
- `slot_pwrctrl_probe()` discovers resources, initializes the pwrctrl context, and registers readiness.
- `slot_pwrctrl_of_match` binds `pciclass,0604` bridge nodes and Renesas `pci1912,0014` xHCI endpoint nodes.

## Control Flow

Probe allocates `struct slot_pwrctrl`. If the node has an OF graph, the driver expects an external power sequencer named `pcie` and skips direct regulator/clock resource collection. Otherwise it collects all regulators on the node and an optional unnamed clock. It installs power callbacks, registers a managed action to free bulk regulator data, initializes the `pci_pwrctrl` context, and calls `devm_pci_pwrctrl_device_set_ready()`.

At power-on time, the pwrseq path calls `pwrseq_power_on()` and returns success. The direct path enables all supplies first, then enables the clock. Power-off calls `pwrseq_power_off()` for pwrseq-backed nodes or disables regulators and the clock for direct resources.

## Dependencies

The driver depends on platform devices, OF matching and graph detection, regulator bulk APIs, optional clocks, power sequencing consumers, and the pwrctrl core exports. It is selected by `PCI_PWRCTRL_GENERIC`, which also selects `POWER_SEQUENCING`.

## Integration Points

The pwrctrl core creates platform devices for matching PCI devicetree nodes. This driver binds those nodes, provides `power_on` and `power_off` callbacks through `struct pci_pwrctrl`, and registers readiness so the PCI bus notifier can handle shared OF nodes. It can integrate with remote endpoint power sequencing through OF graph links or local rails and clocks declared on the PCI node.

## Risks

If clock enable fails after regulators were enabled, `slot_pwrctrl_power_on()` returns the error without disabling the regulators; callers or later cleanup need to unwind power. The pwrseq branch ignores the return value from `pwrseq_power_on()` and always returns zero, which can hide sequencing failures if that API reports errors. The managed release always calls `regulator_bulk_free()` even on pwrseq-only paths where no regulators were collected, so it depends on zero-initialized fields being acceptable.

## Test and Build Signals

Build signals require `CONFIG_PCI_PWRCTRL_GENERIC` with regulator, clock, OF, and power sequencing support. Runtime signals include successful platform-driver binding to compatible PCI nodes and pwrctrl readiness registration. Tests should cover pwrseq-backed nodes, direct regulator-only nodes, direct regulator-plus-clock nodes, regulator acquisition failure, clock acquisition deferral, and power-on failure unwinding expectations.
