# Research: sources/linux/include/trace/events/pci_controller.h

## Purpose
Defines the `pci_controller` trace system for PCIe LTSSM state transitions observed by controller drivers.

## Important APIs/Data Structures
`pcie_ltssm_state_transition` records controller/device identity plus old and new LTSSM state values, using PCIe register constants where needed.

## Control Flow
Controller code emits the tracepoint when the link training and status state machine changes. The tracepoint snapshots the transition and prints old-to-new state information.

## Dependencies
Includes `uapi/linux/pci_regs.h` and `linux/tracepoint.h`.

## Integration Points
Host controller drivers can use the event to debug link bring-up and recovery without adding controller-specific logs.

## Risks
State values are hardware-facing and can be controller-specific in timing. Missing call sites or reordered transitions can make traces incomplete. Link state data may be noisy during unstable hardware conditions.

## Test/Build Signals
Build validates the event. Runtime signals are transition records during PCIe link initialization, reset, or retraining on supported controllers.
