# Research: sources/linux/drivers/pci/endpoint/functions/pci-epf-mhi.c

## Purpose
This file implements a PCI endpoint function driver for Qualcomm MHI endpoint devices. It exposes an endpoint BAR for MHI MMIO, configures MSI, maps host buffers through endpoint-controller address translation, optionally uses DMA engines for transfers, and registers an MHI endpoint controller when the PCI link is up.

## Important APIs/data structures
- `struct pci_epf_mhi_ep_info` describes platform-specific header, BAR, MSI count, MRU, MHI config, and flags.
- `struct pci_epf_mhi` stores EPF state, MHI controller state, MMIO mapping, DMA channels, workqueue, and transfer list.
- `mhi_v1_channels[]` and `mhi_v1_config` define the supported MHI channel layout and MHI version.
- `pci_epf_mhi_event_ops` handles EPC init/deinit, link up/down, and bus-master-enable events.
- `pci_epf_mhi_ids[]` supports `pci_epf_mhi_sa8775p`, `pci_epf_mhi_sdx55`, and `pci_epf_mhi_sm8450`.

## Control flow
Probe allocates driver state, attaches the endpoint header and event ops, and stores platform info from the device ID. Bind maps the endpoint controller's `mmio` resource and obtains the `doorbell` IRQ. EPC init sets the BAR, MSI count, config header, endpoint features, and optional DMA channels. On link up, the driver fills `struct mhi_ep_cntrl` callbacks for IRQ raising, host memory mapping, and sync/async read/write operations, then registers the MHI endpoint controller. Bus-master-enable powers up MHI if the host has enabled DMA. Link-down, EPC deinit, and unbind power down and unregister MHI, deinitialize DMA, clear BARs, and unmap MMIO.

## Dependencies
- Depends on PCI endpoint controller/function APIs, MHI endpoint core, DMAengine, platform resource lookup, and optional OF DMA.
- Requires endpoint controller resources named `mmio` and `doorbell`.
- Optional DMA mode uses DMA slave channels from the endpoint controller parent device.

## Integration points
- Registered as EPF driver `pci_epf_mhi`.
- MHI core uses the callbacks installed in `mhi_ep_cntrl` for address mapping, data movement, and MSI signaling.
- Endpoint controller events drive MHI registration and power state transitions.
- Platform-specific IDs select whether data transfers use iATU copy or DMAengine paths.

## Risks
- DMA deinit is called from several teardown paths; duplicate link/down/deinit sequencing must avoid releasing uninitialized channels.
- The async DMA path allocates transfer records and completes callbacks from a workqueue, so failures must unmap and free correctly.
- Transfer methods serialize with `epf_mhi->lock`, which limits concurrency and must not be held across callbacks.
- Small transfers fall back to iATU memcpy even on DMA platforms; alignment handling must match endpoint-controller requirements.

## Test/build signals
- Build requires `CONFIG_PCI_EPF_MHI` and `MHI_BUS_EP`.
- Runtime validation should cover bind, EPC init, link-up registration, host MHI enumeration, MSI delivery, bus-master-enable power-up, DMA and non-DMA transfers, and link-down cleanup.
- Error logs for missing `mmio`, missing `doorbell`, DMA channel request failure, BAR/MSI/header setup failure, and MHI registration failure indicate integration issues.
