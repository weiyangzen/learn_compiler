# Research: sources/linux/include/linux/pci-ep-cfs.h

## Purpose
Declares ConfigFS group creation and removal helpers for PCI endpoint controllers and endpoint functions.

## Important APIs/Data Structures
The API provides `pci_ep_cfs_add_epc_group()`, `pci_ep_cfs_remove_epc_group()`, `pci_ep_cfs_add_epf_group()`, and `pci_ep_cfs_remove_epf_group()`, all operating on `struct config_group` pointers.

## Control Flow
With `CONFIG_PCI_ENDPOINT_CONFIGFS`, calls create or remove ConfigFS groups. Without it, add helpers return NULL and remove helpers are no-ops.

## Dependencies
Includes `linux/configfs.h`.

## Integration Points
PCI endpoint controller and function registration paths use these helpers to expose endpoint configuration through ConfigFS when enabled.

## Risks
Callers must handle NULL group creation when ConfigFS endpoint support is disabled or fails. Group lifetime must match endpoint object lifetime to avoid dangling ConfigFS entries.

## Test/Build Signals
Build coverage should toggle `CONFIG_PCI_ENDPOINT_CONFIGFS`. Runtime signals include expected endpoint ConfigFS directories appearing and disappearing during EPC/EPF registration and teardown.
