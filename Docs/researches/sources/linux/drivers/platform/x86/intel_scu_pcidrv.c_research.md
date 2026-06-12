# Research: sources/linux/drivers/platform/x86/intel_scu_pcidrv.c

## Purpose
This built-in PCI shim registers the Intel SCU IPC core for PCI-enumerated SCU devices.

## Important APIs/data structures
`intel_scu_pci_probe()` fills `struct intel_scu_ipc_data` with BAR 0 and the PCI IRQ, then calls `intel_scu_ipc_register()`. The PCI ID table lists several Intel device IDs for SCU hardware.

## Control flow
On PCI match, probe enables the device with `pcim_enable_device()`, copies `pdev->resource[0]` and `pdev->irq`, registers the IPC provider, and returns `PTR_ERR_OR_ZERO()`.

## Dependencies
The file depends on PCI core and `linux/platform_data/x86/intel_scu_ipc.h`. It uses `builtin_pci_driver()`, so it is intended as built-in registration rather than a loadable module in this source file.

## Integration points
It is a provider for `intel_scu_ipc.c`. Consumers do not talk to this shim directly; they use the SCU IPC exported APIs after this probe succeeds.

## Risks
The shim assumes BAR 0 contains the IPC register window and the PCI IRQ is valid if interrupt-driven operation is desired. Bind attributes are suppressed to avoid manual binding churn.

## Test/build signals
Build validation is successful linkage with `intel_scu_ipc_register()`. Runtime validation is probe success on listed PCI IDs and the resulting `intel_scu_ipc` core device.
