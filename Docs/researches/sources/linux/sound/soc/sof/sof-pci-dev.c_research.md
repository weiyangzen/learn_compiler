# Research: sources/linux/sound/soc/sof/sof-pci-dev.c

## Purpose
This file provides the generic PCI wrapper for SOF DSP devices. It handles PCI enablement, resource reservation, DMI-based topology/key quirks, path override parameters, runtime PM setup, and delegation to the SOF core.

## Important APIs/Data Structures
It exports `sof_pci_pm`, `sof_pci_probe`, `sof_pci_remove`, and `sof_pci_shutdown` under namespace `SND_SOC_SOF_PCI_DEV`. DMI tables provide topology-name overrides and community-key selection. `SOF_PCI_DISABLE_PM_RUNTIME` is a debug bit that suppresses runtime PM enablement.

## Control Flow
Probe validates the PCI descriptor, allocates `snd_sof_pdata`, enables the PCI device with managed helpers, requests all regions, captures subsystem IDs, selects IPC type from descriptor or deprecated parameter, applies firmware/topology paths, applies DMI community-key and topology quirks, sets a probe-complete callback, and calls `snd_sof_device_probe`. Remove delegates to the SOF core and restores the runtime PM usage counter when appropriate. Shutdown delegates to the core.

## Dependencies
It depends on PCI core, DMI, Intel SoC ACPI matching helpers, SOF descriptors and operations, firmware profile fields, and runtime PM.

## Integration Points
PCI ID tables in platform-specific SOF drivers pass `struct sof_dev_desc` through `driver_data` and use these helpers as driver callbacks.

## Risks
Incorrect DMI matches can force a wrong topology or firmware key path. The deprecated module IPC override can reject probe with invalid values. Runtime PM behavior changes when `sof_pci_debug` disables PM runtime.

## Test/Build Signals
Build requires PCI SOF platform drivers importing the namespace. Runtime signals include successful `pcim_request_all_regions`, correct topology selection on quirked machines, and balanced PM usage around probe/remove.
