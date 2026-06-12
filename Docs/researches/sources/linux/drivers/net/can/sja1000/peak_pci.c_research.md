# Research: sources/linux/drivers/net/can/sja1000/peak_pci.c

## Purpose
This file implements the PEAK PCAN PCI-family SJA1000 adapter driver, including PCI, PCIe, miniPCI, cPCI, PC/104, OEM, and optional ExpressCard LED support.

## Important APIs/data structures
- `struct peak_pci_chan` stores shared config base, previous netdev chain pointer, interrupt clear mask, and optional ExpressCard LED context.
- Optional `struct peak_pciec_card` manages bit-banged I2C, PCA9553 LED state, delayed LED work, and per-channel activity accounting.
- `peak_pci_tbl` maps device IDs to product names.
- `peak_pci_post_irq()` clears PITA interrupt bits after SJA1000 interrupt handling.

## Control flow
Probe enables the PCI device, requests regions, reads subsystem ID to determine channel count, maps config and channel BARs, resets/unmuxes the card, reads optional FPGA firmware version, then allocates one SJA1000 netdev per channel. Channels are linked through `prev_dev`, assigned register callbacks, clock/OCR/CDR, shared IRQ, and PITA interrupt masks. ExpressCard devices initialize I2C bit-banging and LED control before registration. After all channels are registered, the driver enables PITA interrupts. Removal disables interrupts, walks the linked netdev chain, removes optional LED resources, unregisters/frees channels, unmaps BARs, releases regions, and disables PCI.

## Dependencies
The file depends on PCI, MMIO, SocketCAN, SJA1000 core APIs, and optionally `I2C` plus `I2C_ALGOBIT` for `CONFIG_CAN_PEAK_PCIEC`.

## Integration points
The normal SJA1000 callbacks are extended with `post_irq` for PITA interrupt acknowledgment. ExpressCard support overloads the SJA1000 write callback for `SJA1000_MOD` to update LEDs on reset/normal mode transitions and uses netdev byte counters for activity blinking.

## Risks
Channel count is inferred from subsystem ID ranges, so new hardware IDs may need updates. Linked-list cleanup and optional LED ownership are subtle; only the first channel owns the LED card. I2C/LED initialization must occur before `register_sja1000dev()` because later SJA1000 mode writes drive LEDs. Interrupt masks differ per channel and must match hardware wiring.

## Test/build signals
Build uses `CONFIG_CAN_PEAK_PCI`, with ExpressCard paths additionally requiring `CONFIG_CAN_PEAK_PCIEC`. Runtime signals include product/FW logs, channel registration logs, PITA interrupt clearing, working LED state changes on ExpressCard, and clean removal of chained netdevs.
