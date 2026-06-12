# Research: sources/linux/drivers/misc/cardreader/rtsx_pcr.c

## Purpose
This file is the generic Realtek PCIe card-reader controller driver. It owns PCI probe/remove, IRQ handling, command and DMA transport, register/PHY access helpers, runtime/system power management, MFD child creation, card-detect work, and dispatch to per-chip `pcr_ops` implementations.

## Important APIs/data structures
Important exported APIs include register access (`rtsx_pci_write_register()`, `rtsx_pci_read_register()`), PHY access, command batching/sending, DMA map/unmap/transfer, PPBUF read/write, card pull-control, clock/power/voltage wrappers, card-existence checks, unfinished-transfer completion, and OCP helpers.

Key structures are `struct rtsx_pcr`, `struct pcr_handle`, `struct rtsx_slot`, `struct pcr_ops`, `struct rtsx_cr_option`, and `struct rtsx_hw_param` from the shared Realtek PCI header. Local globals include the PCI ID table, the MFD cell array for the SD/MMC child, an IDR for instance IDs, and the `msi_en` module parameter.

## Control flow
Probe enables the PCI device, requests regions, allocates controller and handle objects, assigns an ID, maps the selected BAR, allocates coherent command/SG buffers, enables MSI when possible, requests IRQ, initializes the chip, registers MFD child devices, and enables runtime PM.

Chip initialization dispatches on PCI PID to the matching variant `*_init_params()` function, allocates slots, discovers ASPM/L1SS/LTR state, fetches vendor settings if available, and calls `rtsx_pci_init_hw()`. Hardware initialization enables interrupts, powers SSC, disables ASPM, optionally optimizes PHY, emits common register setup commands, initializes OCP, applies PCIe CLKREQ and L1 policy, runs variant extra initialization, and seeds `card_exist`.

The interrupt handler clears `RTSX_BIPR`, handles OCP/OVP, records SD/MS insert/remove events, completes command/DMA waiters, and schedules delayed card-detect work. Runtime idle moves to a low-power state and may schedule RTD3 suspend; runtime resume reinitializes hardware and signals the child slot.

## Dependencies
The driver depends on Linux PCI, DMA, interrupt, IDR, MFD, runtime-PM, and card/MMC headers. It includes local variant headers `rts5261.h`, `rts5228.h`, and `rts5264.h`, plus `rtsx_pcr.h`. It depends on `linux/rtsx_pci.h` for core structures, register definitions, and inline accessors.

## Integration points
The driver registers a `pci_driver` with Realtek PCI IDs and creates MFD children named by `DRV_NAME_RTSX_PCI_SDMMC`. Child card drivers use the exported GPL symbols to issue commands, transfer data, manage card power, switch voltage/clock, and observe card events. Variant files integrate through `rts*_init_params()` and `pcr_ops`.

## Risks
The command/DMA completion path is interrupt-driven and uses shared completion pointers, so locking discipline around `pcr->done`, `finish_me`, and removal state is critical. Hardware initialization relies on PID-specific BAR selection and many register sequences. Runtime PM can race with child operations if card-event and unfinished-transfer paths are not coordinated. OCP handling can power off cards in IRQ context through variant callbacks.

## Test/build signals
Build signals include `module_pci_driver(rtsx_pci_driver)`, the populated PCI device table, and exported GPL symbols for child drivers. Runtime signals are probe logs, successful MFD child registration, IRQ delivery, command/DMA completion, card-detect callbacks, and clean suspend/resume/runtime-PM cycles. The `msi_en` module parameter allows testing MSI versus shared INTx behavior.
