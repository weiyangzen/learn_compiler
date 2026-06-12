# Research: sources/linux/drivers/net/wireless/ath/ath10k/pci.h

## Purpose

`pci.h` defines the ath10k PCI/AHB bus-private state, PCI target bootstrap structures, constants, and exported PCI helper APIs. It is the shared contract between `pci.c`, copy-engine code, AHB support, and other ath10k modules that need PCI register, diagnostic, interrupt, pipe, or power-control operations.

## Important APIs/Data Structures

- `struct bmi_xfer` tracks BMI CE exchange completion state, expected response handling, and response length.
- `struct pcie_state` is shared with firmware through `HOST_INTEREST->hi_interconnect_state`; it carries target addresses for CE pipe config and service-to-pipe maps plus MSI and PCIe power/config fields.
- `struct ath10k_pci_pipe` binds one copy-engine pipe handle to ath10k state, buffer sizing, pipe number, and pipe-level locking.
- `struct ath10k_pci_supp_chip` pairs a PCI device id with a supported chip revision id.
- `enum ath10k_pci_irq_mode` selects automatic, legacy INTx, or MSI interrupt operation.
- `struct ath10k_pci` stores the PCI device, BAR mapping, CE state, pipe table, diagnostic CE, timers, power-save state/refcount, chip-specific reset/address functions, CE configuration copies, and optional trailing AHB state.
- Public helpers cover MMIO read/write, SOC/local register access, HIF TX/BMI/diagnostic operations, service-to-pipe lookup, queue-space checks, power-down, pipe allocation/init/free, RX posting, flushing, IRQ masking, target init wait, and resource setup/release.

## Control Flow

The header establishes the state layout used by `pci.c`. Probe code allocates `struct ath10k` with a `struct ath10k_pci` private tail, initializes `struct ath10k_pci`, sets chip-specific function pointers, allocates and initializes CE pipes, maps BAR0, configures interrupts, and registers with ath10k core. Runtime paths use the exported MMIO helpers for register access, the HIF APIs for HTT/HTC/BMI traffic, RX-post helpers to keep CE rings supplied, and IRQ helpers for NAPI-driven servicing. Teardown reverses those resources through the exported release and deinit functions.

## Dependencies

The file includes Linux interrupt and mutex primitives plus ath10k `hw.h`, `ce.h`, and `ahb.h`. The shared `pcie_state` and CE config structures must match firmware expectations and the copy-engine descriptors defined in CE-related headers. Public function signatures also depend on ath10k core, HIF SG item, timers, and PCI-specific register constants used by implementation code.

## Integration Points

`ath10k_pci_priv()` is the standard cast from core driver state to PCI-private state. The CE layer uses `ath10k_pci_pipe` and the bus ops installed by PCI code. Firmware bootstrap uses `pcie_state`, `ath10k_tgt_pipe_cfg`, and service-to-pipe maps written through diagnostic access. AHB support is integrated by reserving `struct ath10k_ahb ahb[]` at the end of `struct ath10k_pci` when AHB support is enabled.

## Risks

`struct pcie_state` is a host/firmware ABI and all fields are explicitly 32-bit; changing layout, endian assumptions, or alignment would break firmware startup. `struct ath10k_pci` owns timers, spinlocks, mutexes, and MMIO pointers, so partial setup or teardown ordering bugs can leave active callbacks touching freed resources. PCI power-save fields are sensitive because accessing most MMIO while the device sleeps is documented as dangerous.

## Test/Build Signals

Build signals include successful ath10k PCI/AHB compilation, no structure mismatch warnings, and correct prototypes for users in `pci.c` and bus-specific code. Runtime signals include successful BAR mapping, CE pipe allocation, target initialization, interrupt mode selection, RX replenishment, diagnostic reads/writes, suspend/resume, and clean module remove without timer/workqueue use-after-free reports.
