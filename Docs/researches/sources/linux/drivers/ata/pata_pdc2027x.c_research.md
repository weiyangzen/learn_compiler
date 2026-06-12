# Research: sources/linux/drivers/ata/pata_pdc2027x.c
## Purpose
This file supports Promise PDC20268 through PDC20277 PATA controllers, including the TX2/TX4 and TX2000/133 families. Its main complexity is managing Promise's MMIO timing registers and calibrating the controller PLL so timing remains valid on nonstandard PCI clock inputs.

## Important APIs/Data Structures
The driver defines separate timing tables for PIO, MDMA, and UDMA; helper addressors `port_mmio()` and `dev_mmio()`; and the core callbacks `pdc2027x_cable_detect()`, `pdc2027x_prereset()`, `pdc2027x_mode_filter()`, `pdc2027x_set_piomode()`, `pdc2027x_set_dmamode()`, `pdc2027x_set_mode()`, and `pdc2027x_check_atapi_dma()`. Hardware bring-up is handled by `pdc_read_counter()`, `pdc_detect_pll_input_clock()`, `pdc_adjust_pll()`, and `pdc_hardware_init()`.

## Control Flow
Probe allocates a two-port host, maps the MMIO BAR, wires up per-port command and BMDMA offsets, calibrates the PLL through the decrementing byte counter test, and then activates a shared-IRQ libata host. On UDMA133-capable boards, libata mode setting is intercepted so the driver can overwrite hardware-autoprogrammed timing registers after `SET FEATURES`; ATAPI DMA is filtered through a command whitelist to avoid lost-IRQ problems.

## Dependencies
The file depends on PCI MMIO mapping, libata BMDMA helpers, `ktime` and sleep primitives for PLL measurement, and Promise-specific extended register layouts. Power-management resume also depends on being able to rerun hardware initialization after libata restores PCI state.

## Integration Points
The PCI ID table carries a `driver_data` board index that selects either the UDMA100 or UDMA133 capability template. The driver also integrates with libata through both standard callbacks and a Promise-specific mode filter that constrains some slave-device UDMA6 combinations.

## Risks
PLL measurement and adjustment are timing-sensitive and board-specific, so errors there can corrupt every subsequent timing register computation. The mode-filter heuristic is also fragile because it relies on device model strings and paired-device state, and the comments around the Maxtor/UDMA6 restriction do not line up cleanly with the condition that is actually implemented.

## Test/Build Signals
The file includes extensive `dev_dbg()` and `ata_port_dbg()` instrumentation around timing and PLL setup, which is the clearest runtime signal that the calibration path is executing. Build and autoload signals are standard PCI metadata plus the distinct capability difference between the UDMA100 and UDMA133 board templates.
