# Research: sources/linux/drivers/pci/pcie/err.c

## Purpose

`err.c` implements the generic PCIe error recovery sequence used by AER and DPC. It broadcasts PCI error handler callbacks to affected devices, coordinates runtime PM references, invokes subordinate reset when needed, clears native AER status after success, and reports permanent failure when recovery cannot complete.

## Important APIs/Data Structures

The main external API is `pcie_do_recovery(struct pci_dev *dev, pci_channel_state_t state, pci_ers_result_t (*reset_subordinates)(struct pci_dev *pdev))`. Internal helpers include `merge_result()`, callback reporters for `error_detected`, `mmio_enabled`, `slot_reset`, `resume`, and permanent failure, plus `pci_walk_bridge()` for selecting either a subordinate bus walk or a single-device callback.

The code uses standard `struct pci_error_handlers` callbacks from PCI drivers and `pci_ers_result_t` values to merge device votes.

## Control Flow

`pcie_do_recovery()` first identifies the recovery bridge. If the detecting device is a Root Port, Downstream Port, RCEC, or RCiEP, recovery runs from that device; otherwise it uses the upstream bridge so all devices under the same port are included. It gets runtime PM references for all affected devices, broadcasts `error_detected()` with frozen or normal state, and merges votes.

If all devices can recover, it broadcasts `mmio_enabled()`. If reset is requested or the channel is frozen, it calls the supplied reset callback. If reset was needed, it broadcasts `slot_reset()`. On complete recovery, it broadcasts `resume()`, clears device/AER nonfatal status when native AER is controlled by the OS, drops PM references, and logs success.

On failure, it drops PM references, broadcasts permanent-failure `error_detected()` with `pci_channel_io_perm_failure`, emits uevents, and logs failure.

## Dependencies

The file depends on PCI driver error handler contracts, runtime PM, PCI device I/O state helpers from `pci.h`, host bridge native AER ownership state, AER status clearing, and PCI bus walking.

## Integration Points

`aer.c` calls this for nonfatal and fatal AER recovery with `aer_root_reset()`. `dpc.c` and `edr.c` call it with `dpc_reset_link()` after containment. `portdrv.c` supplies PCIe port driver error handlers so port services can participate in recovery.

## Risks

Recovery behavior is sensitive to merged votes. A single endpoint without an `error_detected()` callback can stop recovery for the subtree. Invalid state transitions prevent recovery. Reset callbacks are supplied by callers, so incorrect bridge selection or reset failure leads to permanent failure reporting. Runtime PM references must be balanced on all success and failure paths.

## Test/Build Signals

Build signal is `CONFIG_PCIEAER`, because this file is built with AER support. Runtime signals include ordered driver callbacks (`error_detected`, `mmio_enabled`, `slot_reset`, `resume`), correct uevents from `pci_uevent_ers()`, balanced runtime PM gets/puts, native status clearing after success, and success/failure logs under injected AER and DPC events.
