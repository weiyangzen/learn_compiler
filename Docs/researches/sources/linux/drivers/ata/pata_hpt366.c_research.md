# Research: sources/linux/drivers/ata/pata_hpt366.c

## Purpose
`pata_hpt366.c` supports early HighPoint HPT366/HPT368 UDMA66 controllers. It selects one of several precomputed timing tables based on detected PCI clock, filters out known-bad drives for high DMA modes, and configures each controller function as a one-channel libata BMDMA host.

## Important APIs and data structures
- `struct hpt_clock` plus `hpt366_40[]`, `hpt366_33[]`, and `hpt366_25[]` map transfer modes to complete 32-bit timing register values for different PCI clocks.
- `hpt36x_find_mode()` looks up the timing word for a requested transfer mode from the clock table stored in `host->private_data`.
- `hpt366_filter()` removes problematic UDMA modes for known ATA models and disables DMA entirely for ATAPI devices.
- `hpt36x_cable_detect()` reads the per-function cable bit.
- `hpt366_set_mode()` applies the timing word while preserving unrelated bits and clearing FIFO/PIO-MST enable fields.
- `hpt366_prereset()` checks global enable bits and clears a controller reset/state-machine bit before normal libata prereset.

## Control flow
1. Probe enables the PCI function, rejects later chips with revision greater than 2, and runs `hpt36x_init_chipset()` to normalize PCI latency/cache settings and force both channels enabled when appropriate.
2. It reads config dword `0x40` to infer PCI clock and selects the matching timing table, storing it in host private data.
3. The controller is registered through `ata_pci_bmdma_init_one()` with one active port per PCI function.
4. Runtime mode negotiation passes through `hpt366_filter()`, then PIO/DMA setup uses `hpt366_set_mode()` to install the precomputed timing word.
5. Resume reruns chipset init and resumes the host.

## Dependencies
The file depends on PCI config-space access, libata BMDMA support, ATA identify-string parsing for blacklist matching, and static timing-table data rather than runtime timing computation.

## Integration points
Integration is per-PCI-function rather than the usual two-port IDE model, and the timing engine is externalized into `host->private_data`. The driver also integrates with known-drive quirks by parsing ATA identify strings directly.

## Risks
Hardcoded drive blacklists and fixed timing tables are the main maintenance risk. If a new problematic model appears, the filter will not catch it. The source also explicitly excludes later HPT37x/30x chips that report similar IDs, so probe correctness depends on revision filtering.

## Test/build signals
Build signals include blacklist warning messages, PM resume support, and explicit comments about later-chip rejection. There are no tests. Validation should cover clock-table selection, cable detect, blacklist enforcement, and correct single-channel-per-function attachment.
