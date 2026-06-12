# Research: sources/linux/drivers/net/wireless/ath/ath12k/hif.h

## Purpose
`hif.h` defines the Host Interface abstraction for ath12k bus-specific operations. It lets core, HAL, CE, HTC, and power-management code access PCI/AHB-like services without hard-coding the transport implementation.

## Important APIs/data structures
`struct ath12k_hif_ops` contains callbacks for MMIO read/write, IRQ enable/disable, CE IRQ control, start/stop, power up/down, suspend/resume, service-to-pipe mapping, MSI vector/address lookup, CE MSI index lookup, panic handling, and coredump download. Static inline wrappers provide the public interface and optional-callback fallbacks.

## Control flow
Callers invoke inline wrappers on `ab->hif.ops`. Required operations such as read/write, IRQ control, start/stop, and service-to-pipe mapping are called directly. Optional operations return `-EOPNOTSUPP`, default to no-op, return success for suspend/resume, use CE ID as MSI index, or return `NOTIFY_DONE` when absent.

## Dependencies
It includes `core.h` and depends on `struct ath12k_base`, bus-specific operation tables, kernel error codes, boolean suspend state, and MSI data types.

## Integration points
HAL uses `ath12k_hif_write32()` to publish UMAC ring pointers. HTC uses service-to-pipe mapping when connecting services. CE and interrupt setup use MSI and IRQ helpers. Core power and crash paths use power, suspend, panic, and coredump hooks.

## Risks
The abstraction assumes `ab->hif.ops` and required callbacks are initialized before use; there are no guards for missing required methods. Optional no-op behavior can hide unsupported platform features if callers do not check return values. Service-to-pipe mapping correctness is critical for HTC/WMI/HTT routing.

## Test/build signals
Build validates callback signatures for bus implementations. Runtime signals include successful power-up/start, mapped HTC services, active interrupts/MSI vectors, working suspend/resume where supported, and valid MMIO ring pointer writes.
