# Research: sources/linux/drivers/infiniband/hw/hfi1/pcie.c

## Purpose

This file contains HFI1 PCIe utility and recovery logic. It enables and tears down the PCI device, maps the HFI1 CSR and PIO BAR windows, records PCI config state for reset recovery, tunes PCIe payload/read-request capabilities, handles PCI error callbacks, and performs the HFI1-specific PCIe Gen3 transition recipe.

## Important APIs/Data Structures

- `hfi1_pcie_init()` enables the PCI function, requests BAR regions, configures DMA masks, and sets bus mastering.
- `hfi1_pcie_ddinit()` maps BAR0 into `dd->kregbase1`, `dd->kregbase2`, `dd->piobase`, and `dd->rcvarray_wc`, then marks `HFI1_PRESENT`.
- `save_pci_variables()` and `restore_pci_variables()` preserve BAR, command, MSI-X, PCIe device/link control, and optional TPH config fields across resets.
- `pcie_speeds()` and `update_lbus_info()` populate `dd->lbus_width`, `dd->lbus_speed`, `dd->lbus_info`, and `dd->link_gen3_capable`.
- `hfi1_pci_err_handler` registers AER callbacks for detected errors, MMIO re-enable, slot reset, and resume.
- Gen3 module parameters include `pcie_target`, `pcie_force`, `pcie_retry`, `pcie_pset`, `pcie_ctle`, and `hfi1_pcie_caps`.

## Control Flow

- Normal probe first calls `hfi1_pcie_init()` for generic PCI setup, then `hfi1_pcie_ddinit()` once `struct hfi1_devdata` exists and BAR offsets can be interpreted.
- `hfi1_pcie_ddinit()` validates the BAR length against `TXE_PIO_SEND + TXE_PIO_SIZE`, maps the register windows, reads `CCE_REVISION` to verify CSR access, sizes the receive array, and maps PIO memory with write-combining.
- `pcie_speeds()` checks endpoint and parent capabilities, records whether Gen3 is possible, then records current link speed and width.
- `tune_pcie_caps()` enables PCIe extended tags, verifies access to a root-port parent, then raises max payload size and max read request size within supported and module-parameter limits.
- PCI error callbacks distinguish normal, frozen, and permanent-failure channels. Frozen channels request reset; permanent failures clear `HFI1_PRESENT` and call `hfi1_disable_after_error()`.
- `do_pcie_gen3_transition()` validates target speed, acquires the SBus resource, disables thermal polling, downloads PCIe firmware, programs EQ/CTLE/port-logic registers, arms gasket reset handling, triggers secondary bus reset through the parent bridge, restores saved PCI config, checks gasket status and link speed/width, then retries if configured.

## Dependencies

- Linux PCI, PCIe capability, DMA mask, AER, delay, I/O mapping, and module-parameter APIs.
- HFI1 device state from `struct hfi1_devdata`, including BAR pointers, PCI config snapshots, send-control locks, firmware/resource helpers, and link metadata.
- Hardware definitions from `chip_registers.h` and ASPM helpers from `aspm.h`.
- SBus, gasket, firmware, thermal polling, and LED helpers provided by other HFI1 files.

## Integration Points

- BAR mappings established here are consumed by almost every HFI1 subsystem through CSR accessors and PIO send-buffer writes.
- Saved PCI variables are required by chip reset and the Gen3 secondary-bus-reset path.
- `hfi1_pci_err_handler` is registered with the PCI driver so platform AER events can drive HFI1 recovery.
- Gen3 transition interacts with firmware loading, SBus ownership, ASPM policy, parent bridge link control, and device reinitialization.

## Risks

- Incorrect BAR sizing or offset assumptions can map the wrong hardware window and break all CSR/PIO access.
- `hfi1_pcie_cleanup()` disables the device before releasing regions; changes to error unwinds must preserve that ordering.
- Gen3 transition performs a secondary bus reset during probe and assumes no sibling device shares the bus; violating that assumption is explicitly rejected.
- PCI config restore covers known fields only. Newly required config state after hardware or kernel changes would need to be added.
- Firmware download, EQ table validation, gasket status, and link-width checks have many partial-failure paths; retry handling must not leave thermal polling or SBus resources stuck.

## Test/Build Signals

- Build signal: this file depends on PCIe constants, HFI1 CSR names, and `struct pci_error_handlers`; compile errors usually reveal API drift quickly.
- Probe signal: logs for UC/WC mappings, `RcvArray count`, and `PCIe,...` link info indicate the common init path reached CSR access.
- Reset signal: `save_pci_variables()`/`restore_pci_variables()` should complete without "Unable to read/write PCI config" messages during reset or Gen3 transition.
- Gen3 signal: transition logs should show firmware download, target speed programming, gasket status, and final `new speed and width` matching target speed without retry exhaustion.
