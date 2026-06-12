# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_irq.h

## Purpose
This header declares the IRQ and doorbell API used by IOSM PCIe, IMEM, protocol, and PM layers.

## Important APIs/Data Structures
The file forward-declares `struct iosm_pcie` and declares `ipc_doorbell_fire`, `ipc_release_irq`, and `ipc_acquire_irq`. There are no data structures beyond the forward declaration.

## Control Flow
Callers acquire IRQ resources during PCIe probe, fire doorbells whenever AP must notify CP of IPC, sleep, or head-pointer updates, and release IRQ resources during teardown or probe failure.

## Dependencies
This header intentionally keeps dependencies small. Implementations require PCI/MSI APIs and the `iosm_pcie` layout, but callers only need the function declarations.

## Integration Points
Included by `iosm_ipc_pcie.h`; PM macros call `ipc_doorbell_fire`; IMEM boot and IPC state transitions also fire doorbells through this API.

## Risks
Because doorbell data values are interpreted by CP firmware, call sites must pass the correct IRQ number and payload for the active protocol state. Header-level changes ripple into almost every low-level module.

## Test/Build Signals
Build signals are successful linkage of IRQ functions. Runtime signals are probe-time IRQ acquisition, working CP notifications after doorbells, and clean IRQ release on remove.
