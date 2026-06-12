# Research: sources/linux/drivers/net/can/ctucanfd/ctucanfd_pci.c

## Purpose
`ctucanfd_pci.c` is the PCI/PCIe bus wrapper for CTU CAN FD IP cores. It enables PCI resources, maps BARs, detects core count, optionally enables MSI, creates one CAN netdevice per core through the common CTU probe, and controls board-level interrupt routing.

## Important APIs/data structures
- `struct ctucan_pci_board_data` stores BAR mappings, CRA base, list of netdevices, and MSI state.
- PCI IDs include TEDIA CTUCAN version 2.1.
- `ctucan_pci_set_drvdata()` adds each core's private state to the board list and sets shared IRQ flags.
- PM ops reuse `ctucan_suspend()` and `ctucan_resume()`.

## Control flow
Probe enables the PCI device, requests regions, tries MSI, maps BAR1 for core registers and BAR0 for control registers, determines number of cores, allocates board data, probes the first core and then additional cores at `0x4000` increments, then enables Avalon-to-PCIe interrupts. Remove disables the board interrupt, unregisters and frees all CAN devices from the board list, unmaps BARs, disables MSI, releases regions, and disables the device.

## Dependencies
- Depends on `ctucanfd.h` exported common functions.
- Uses Linux PCI APIs, MMIO accessors, linked lists, and IRQ flags.
- Assumes the common CTU clock rate is 100 MHz for PCI cores.

## Integration points
- Common probe handles netdev creation; this file supplies MMIO base, IRQ, TXT buffer count, fixed clock rate, and driver-data callback.
- Multiple CAN cores share one PCI device and likely one IRQ.
- The CRA interrupt-enable register gates board-level interrupt delivery.

## Risks
- Error cleanup uses adjusted MMIO pointers after iterating cores; unmap bases must remain correct.
- MSI enable is best-effort and falls back to shared IRQ, but board register programming differs when MSI succeeds.
- Core count is taken from a board ID register for newer layouts or forced to two for older data mode.
- If one later core fails to initialize, the driver keeps earlier cores registered.

## Test/build signals
- Build with `CONFIG_CAN_CTUCANFD_PCI` should link against the common CTU module.
- Runtime signals include PCI probe logs for BARs, optional MSI enabled log, CTU ID/core count detection, successful registration of at least one CAN netdevice, and removal freeing all listed peers.
