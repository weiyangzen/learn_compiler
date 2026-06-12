# Research: sources/linux/drivers/pci/pcie/dpc.c

## Purpose

`dpc.c` implements the PCIe Downstream Port Containment service driver. DPC contains downstream errors by disabling the link in hardware, reports diagnostic information, coordinates recovery with the PCIe error recovery core, handles surprise removal cases, and exposes DPC save/restore helpers.

## Important APIs/Data Structures

Important public functions are `pci_save_dpc_state()`, `pci_restore_dpc_state()`, `pci_dpc_init()`, `dpc_process_error()`, `dpc_reset_link()`, and, when hotplug support is enabled, `pci_dpc_recovered()`. The file uses per-device fields such as `dpc_cap`, `dpc_rp_extensions`, `dpc_rp_log_size`, and private flags `PCI_DPC_RECOVERED` and `PCI_DPC_RECOVERING`.

`rp_pio_error_string[]` maps Root Port PIO error bits to diagnostics. A wait queue coordinates DPC completion with hotplug.

## Control Flow

Device initialization locates the DPC extended capability, detects Root Port extensions, and derives RP PIO log size. Service probe requires native AER control or `dpc-native`, requests a threaded IRQ, enables DPC for fatal errors plus interrupt generation, logs capabilities, and allocates save state.

The hard IRQ checks DPC interrupt status, clears the interrupt bit, and wakes the threaded handler if a DPC trigger is present. The threaded handler treats hotplug surprise removal specially: it waits for link down, clears raw AER/DPC status, clears surprise-down related errors, clears the DPC trigger, and wakes waiters without recovery. Normal DPC handling logs trigger reason and AER details, then calls `pcie_do_recovery()` with frozen channel state and `dpc_reset_link()`.

`dpc_reset_link()` marks recovery active, waits for link inactive, waits for Root Port inactive when RP extensions exist, clears DPC Trigger Status, waits for secondary bus return, records recovered/disconnected state, and wakes waiters.

## Dependencies

The file depends on PCIe config access, AER helpers for error information and status clearing, PCIe recovery via `pcie_do_recovery()`, link wait and secondary-bus wait helpers, IRQ threading, and hotplug synchronization when configured.

## Integration Points

It registers `PCIE_PORT_SERVICE_DPC` with the PCIe port service bus. `edr.c` reuses `dpc_process_error()` and `dpc_reset_link()` for firmware-notified EDR events. Hotplug uses `pci_dpc_recovered()` to distinguish DPC-caused link changes from real insertion/removal events.

## Risks

DPC recovery is highly stateful. Failing to clear DPC Trigger Status prevents the port from leaving containment. Treating surprise removal as normal recovery can produce noisy or incorrect errors. DPC ownership can conflict with firmware unless native controls are respected. RP PIO log size validation protects against invalid hardware/firmware values.

## Test/Build Signals

Build signals include `CONFIG_PCIE_DPC`, `CONFIG_PCIEAER`, optional `CONFIG_HOTPLUG_PCI_PCIE`, and `CONFIG_PCIE_EDR`. Runtime signals include DPC service probe logs, containment event logs, AER detail printing for uncorrectable triggers, successful `device recovery successful` messages from recovery, hotplug ignoring DPC-induced link events, and correct suspend/resume enabling/disabling of DPC.
