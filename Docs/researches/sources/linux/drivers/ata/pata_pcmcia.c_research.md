# Research: sources/linux/drivers/ata/pata_pcmcia.c
## Purpose
This file provides a libata driver for PCMCIA ATA and ATAPI adapters, including CompactFlash cards and assorted IDE bridges. It wraps the PCMCIA resource model around a mostly standard PIO-only libata host and adds a few card-specific quirks.

## Important APIs/Data Structures
Important routines are `pcmcia_set_mode()`, `pcmcia_set_mode_8bit()`, `ata_data_xfer_8bit()`, `pcmcia_8bit_drain_fifo()`, `pcmcia_check_one_config()`, `pcmcia_init_one()`, and `pcmcia_remove_one()`. Two port-operation tables split the normal 16/32-bit PIO path from a special 8-bit emulated path.

## Control Flow
Probe configures PCMCIA flags, loops available configurations through `pcmcia_check_one_config()`, enables the device, maps the command and control windows, and chooses either the standard PIO ops or the 8-bit quirk ops based on the card ID. It then allocates one or two libata ports depending on resource size and activates the host on a shared IRQ.

## Dependencies
The file depends on libata SFF support, the PCMCIA core and CIS helpers, and device-managed I/O port mappings. It also relies on card identification fields such as `manf_id` and `card_id` for several behavior quirks.

## Integration Points
The large `pcmcia_device_id` table is the main integration surface, letting the PCMCIA subsystem autoload this driver for many flash cards and bridge adapters. Removal detaches the libata host and then disables the PCMCIA device, so teardown is shared with the card-services lifecycle rather than PCI or platform logic.

## Risks
The "ghost device" suppression in `pcmcia_set_mode()` compares identify strings and can disable the slave if the firmware, product, and serial fields all match, which is sensible but heuristic. The 8-bit path also bypasses normal tuning almost completely, so cards that need that quirk may behave very differently from the mainstream path.

## Test/Build Signals
The device-ID table is a strong build-time and runtime signal because it defines the supported hardware surface explicitly. Runtime warnings about ghost devices and FIFO draining also provide useful indications that one of the PCMCIA-specific compatibility paths was actually exercised.
