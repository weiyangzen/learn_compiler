# Research: sources/linux/arch/mips/pci/ops-lantiq.c

## Purpose
Implements low-level PCI configuration-space access for Lantiq SoCs using a mapped config window and EBU locking.

## Important APIs/Data Structures
Primary APIs are `ltq_pci_read_config_dword` and `ltq_pci_write_config_dword`, which are used as `pci_ops` callbacks by Lantiq host-controller code. The helper `ltq_pci_config_access` computes the config-window address and serializes access with `ebu_lock`.

## Control Flow
The helper first rejects unsupported buses or slots, including the SoC’s own device function. It then takes `ebu_lock`, computes the config-space address within `ltq_pci_mapped_cfg`, performs the read/write with byte-swapping, clears possible master-abort state by copying a status word through the special SoC slot, and returns device-not-found if the read data is all ones. The wrappers add byte/halfword masking for sub-dword accesses.

## Dependencies
Depends on `ltq_pci_mapped_cfg`, `ebu_lock`, Lantiq MMIO helpers, and constants from `pci-lantiq.h`.

## Integration Points
This is the config backend paired with the separate Lantiq host-controller driver. It is the serialized path used by generic PCI probing and all later config-space accesses.

## Risks
The code relies on special-case knowledge of the SoC’s own function number and on byte swapping through a raw mapped window. Incorrect locking or abort clearing could corrupt concurrent EBU users or misreport device presence.

## Test/Build Signals
Runtime signals include successful config access to valid slots, clean `PCIBIOS_DEVICE_NOT_FOUND` for invalid slots, and stable operation under concurrent PCI probing on Lantiq hardware.
