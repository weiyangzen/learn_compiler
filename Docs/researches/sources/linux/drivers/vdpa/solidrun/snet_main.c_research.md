# Research: sources/linux/drivers/vdpa/solidrun/snet_main.c

## Purpose
This file implements the SolidRun SNET PCI vDPA driver. It discovers PF configuration from DPU-provided BAR data, enables SR-IOV, probes VFs, registers vDPA devices, programs DPU runtime config, and handles queue/status/config operations.

## Important APIs/Data Structures
The key `vdpa_config_ops` table is `snet_config_ops`. Important helper groups include IRQ handlers/allocation, VQ address/state/readiness callbacks, DPU config writer `snet_write_conf`, PF config discovery helpers, VQ allocation, and PF/VF probe/remove functions. State structures come from `snet_vdpa.h`: `psnet`, `snet`, `snet_cfg`, `snet_dev_cfg`, and `snet_vq`.

## Control Flow
PF probe enables PCI, maps all non-empty BARs, detects the BAR containing the SNET signature, reads general/device config, optionally allocates PF MSI-X vectors, enables SR-IOV, and optionally registers hwmon. VF probe locates its config by VF id, allocates MSI-X vectors if not using PF vectors, allocates the vDPA device, maps the VF BAR, clears control registers, builds VQs, reserves IRQ indices, and registers the vDPA device. DRIVER_OK status requests IRQs and writes the full SNET config to the DPU; reset destroys the DPU-side device, clears queues/callbacks/status, and frees IRQs.

## Dependencies
The file depends on PCI/SR-IOV, MSI-X, vDPA core, virtio status/features/config structures, SNET control helpers from `snet_ctrl.c`, optional hwmon support, and DPU-defined BAR config layout.

## Integration Points
The vDPA bus calls `snet_config_ops`. The PF portion supplies shared config and optional IRQ pool for VFs. The VF portion is the actual vDPA endpoint. Control operations integrate through `snet_destroy_dev`, `snet_read_vq_state`, `snet_suspend_dev`, and `snet_resume_dev`.

## Risks
DPU config parsing trusts BAR layout after signature detection and must reject overlarge per-device host config. IRQ allocation may occur on PF or VF depending on flags, so remove/free paths must mirror the chosen mode. `snet_write_conf` writes the magic signature last and waits for DPU ACK; a timeout leaves status FAILED. Older config versions cannot set arbitrary VQ state.

## Test/Build Signals
Runtime logs show config version, BAR selection, SR-IOV enablement, device creation/destruction, and failures in IRQ allocation, config read, vDPA registration, or DPU config ACK. A functional test is PF probe followed by VF vDPA registration and DRIVER_OK transition.
