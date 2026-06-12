# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/pcie.h

## Purpose

`pcie.h` defines the PCIe bus contract used by the mwifiex PCIe implementation. It centralizes firmware names, PCI vendor/device IDs, chip revisions, scratch-register offsets, interrupt bits, descriptor flags, DMA descriptor layouts, per-card runtime state, MSI-X context, and inline TX ring predicates.

## Important APIs and Data Structures

- Firmware name macros identify default PCIe firmware images for 88W8766, 88W8897, and 88W8997 variants.
- PCI ID macros define Marvell vendor IDs and supported device IDs for 88W8766P, 88W8897, and 88W8997.
- Revision and chip-detection macros drive firmware filename selection in `pcie.c`.
- `struct mwifiex_pcie_card_reg` describes a chip's PCIe register map and behavioral flags: command/response scratch registers, TX/RX/event ring pointer registers, driver-ready register, ring masks and rollover bits, descriptor flags, PFU enablement, sleep-cookie presence, firmware-dump registers, and MSI-X support.
- `struct mwifiex_pcie_device` packages a register map with firmware download block size, TX buffer size, firmware dump support, memory dump region table, memory type count, and extended-scan capability.
- `struct mwifiex_evt_buf_desc`, `struct mwifiex_pcie_buf_desc`, and `struct mwifiex_pfu_buf_desc` are packed DMA descriptor formats shared with firmware.
- `struct mwifiex_msix_context` carries PCI device and message ID into the interrupt handler.
- `struct pcie_service_card` is the PCIe bus state object. It owns the PCI device pointer, adapter pointer, chip metadata, firmware completion, TX/RX/event rings, SKB arrays, command buffers, sleep cookie, mapped BARs, MSI/MSI-X state, work item, reset state, and quirk bitmask.
- `mwifiex_pcie_txbd_empty()` and `mwifiex_pcie_txbd_not_full()` encode device-specific TX ring full/empty tests.

## Control Flow

This header does not perform standalone work, but it defines the state and constants that make the `pcie.c` control flow possible. During probe, `pcie.c` fills `pcie_service_card.pcie` with one of the chip descriptors. During initialization, the ring sizes and descriptor formats are chosen from `mwifiex_pcie_card_reg.pfu_enabled`. During transfer, the ring helper predicates decide whether TX descriptors are available and whether a flush is complete. During firmware selection, device IDs and revision constants choose the module firmware name.

The inline ring helpers branch on `card->dev->device`. For 88W8766P, TX empty means masked write and read pointers match while rollover differs, and not-full means either pointer index or rollover differs. For 88W8897/88W8997, TX empty means both masked pointer and rollover match, while not-full means either pointer index differs or rollover matches. These inverted rollover rules reflect different firmware pointer encodings.

## Dependencies

- Includes Linux completion, PCI, and interrupt headers for types embedded in `pcie_service_card`.
- Includes `decl.h` and `main.h` for mwifiex adapter, SKB/DMA helper macros, memory dump mappings, and shared driver state.
- Uses kernel bit macros, DMA address types, packed structure attributes, and optional `CONFIG_PCI` MSI-X entries.

## Integration Points

- `pcie.c` is the primary consumer. It instantiates chip-specific `mwifiex_pcie_card_reg` and `mwifiex_pcie_device` objects, allocates and manipulates `pcie_service_card`, and uses all descriptor layouts.
- `pcie_quirks.h` includes this header so quirk APIs can accept `struct pcie_service_card`.
- Shared mwifiex code can see PCIe-specific hooks and state indirectly through `main.h`, which includes this header.
- Firmware and hardware contracts depend on this file's descriptor packing and register constants; mismatches here affect DMA ownership and interrupt processing.

## Risks

- `pcie_service_card` contains fixed-size arrays sized by `MWIFIEX_MAX_TXRX_BD` and `MWIFIEX_MAX_EVT_BD`; descriptor count changes require matching mask and firmware contract changes.
- Descriptor structures are `__packed` and shared with firmware. Any field reorder, widening, or alignment change would break DMA interpretation.
- Ring helper logic is device-specific and easy to invert; incorrect rollover handling can make the driver believe TX is full or empty incorrectly.
- Register constants are used as offsets into mapped PCI BAR space. A wrong offset can write firmware-visible state into the wrong register.
- `pcie_quirks.h` currently exposes a quirk bit defined outside this header but stored in `pcie_service_card.quirks`, so quirk consumers must include the correct headers together.

## Test and Build Signals

- Header build coverage comes through `pcie.o`, `pcie_quirks.o`, and any shared mwifiex source including `main.h`.
- Compile failures here are likely to appear in PCIe builds through missing PCI/MSI-X types, descriptor field mismatches, or undefined ring constants.
- Runtime validation should focus on TX queue progress, RX refill progress, event ring recycling, correct firmware selection, and successful behavior on all supported device IDs because the inline helpers select behavior by device ID.
