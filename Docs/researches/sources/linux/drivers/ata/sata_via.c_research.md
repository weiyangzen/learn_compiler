# Research: sources/linux/drivers/ata/sata_via.c

## Purpose

`sata_via.c` supports multiple VIA SATA families including VT6420, VT6421, and VT8251. The file combines standard libata setup with controller-specific SCR access, hotplug behavior, mixed SATA/PATA topology handling, and several hardware-specific quirks, especially around broken SCR access and Western Digital interoperability.

## Important APIs And Data Structures

- `enum board_ids_enum` and the `svia_pci_tbl` map PCI IDs to the three supported controller families.
- `struct svia_priv` carries the `wd_workaround` state that can be enabled dynamically after a specific error signature.
- Separate `ata_port_operations` tables exist for VT6420 SATA, VT6421 SATA, VT6421 PATA, and VT8251.
- `vt8251_scr_read()` and `vt8251_scr_write()` emulate SATA SCRs from PCI config-space fields instead of direct MMIO.
- `vt6420_prereset()` implements the controller-specific safe SCR access sequence required during probe.
- `vt642x_interrupt()` extends generic BMDMA interrupt handling with hotplug detection based on `SERR_PHYRDY_CHG`.
- `svia_configure()` enables channels, routes interrupts, puts the device into native mode, enables hotplug, and optionally applies the WD FIFO watermark workaround.

## Control Flow

1. `svia_init_one()` validates BAR sizing, chooses a family-specific host-preparation function, allocates `struct svia_priv`, applies controller configuration, and activates the host using either generic BMDMA IRQ handling or the custom hotplug-aware interrupt wrapper.
2. `vt6420_prepare_host()`, `vt6421_prepare_host()`, and `vt8251_prepare_host()` each build the libata host differently: VT6420 and VT8251 use prepared BMDMA hosts, while VT6421 manually assembles a 3-port mixed SATA/PATA host.
3. During probe/reset on VT6420, `vt6420_prereset()` performs the limited SCR access sequence considered safe for that hardware and suppresses reset when the link is offline.
4. At runtime, standard I/O mostly uses inherited libata behavior, but taskfile loading goes through `svia_tf_load()` to preserve the device register when `ctl` changes.
5. Error handling for VT6421 can dynamically enable the WD workaround if a specific SError pattern is seen, then resume with quieter EH logging.
6. Resume re-applies the WD workaround if it had been enabled before suspend.

## Dependencies

- Depends on PCI, libata BMDMA/SFF helpers, and standard libata EH.
- Uses controller-specific PCI config registers to emulate SCR state on VT8251 and to configure native mode/hotplug behavior on VIA chips.
- Mixed SATA/PATA operation depends on both libata SATA logic and libata/PATA timing hooks.

## Integration Points

- Integrates as a multi-family PCI driver with different host layouts and ops tables per family.
- VT6421 exposes both SATA and PATA ports in one host, making this driver an integration point between two different ATA personalities.
- The `vt6420_hotplug` module parameter changes both SCR access exposure and interrupt handling.

## Risks

- VT6420 SCR access is explicitly dangerous outside a narrow sequence; genericizing that code would be hazardous.
- Dynamic WD workaround enablement changes transfer characteristics after an observed fault, so reproducing field behavior requires the right error conditions.
- The driver mixes multiple controller families and one mixed SATA/PATA host model in a single file, increasing regression surface.

## Test/Build Signals

- Built as the VIA SATA PCI driver in `drivers/ata`.
- Important coverage includes VT6420 probe/reset, VT6421 mixed-port mode, VT8251 SCR emulation, hotplug IRQ handling, and suspend/resume with the WD workaround state preserved.
- Runtime logs identifying controller mode and workaround activation are key diagnostics.
