# Research: sources/linux/drivers/media/pci/cx23885/cx23885-cards.c

## Purpose
Defines cx23885 board identities, PCI subsystem mappings, board-specific GPIO/reset setup, tuner callbacks, IR initialization, EEPROM reporting, transport stream defaults, and NetUP firmware/JTAG setup.

## Important APIs/Data Structures
Important exported data/functions include `cx23885_boards`, `cx23885_bcount`, `cx23885_subids`, `cx23885_idcount`, `cx23885_card_list`, `cx23885_tuner_callback`, `cx23885_gpio_setup`, `cx23885_ir_init`, `cx23885_ir_fini`, `cx23885_ir_pci_int_enable`, and `cx23885_card_setup`. Module parameters are `netup_card_rev` and `enable_885_ir`.

## Control Flow
Probe logic uses subsystem IDs to select a board table entry. `cx23885_gpio_setup` performs per-board reset and MC417/GPIO pin programming. `cx23885_card_setup` reads EEPROM where relevant, sets transport port defaults, conditionally loads AV core subdevices, attaches audio helper subdevices, initializes NetUP hardware, and may request/configure Altera firmware. IR functions choose between cx23888 IR, AV-core IR, or external I2C keyboard support depending on board and module parameter.

## Dependencies
Depends on cx23885 core headers, tuner/frontend helpers, tveeprom, firmware loader, Altera STAPL support, NetUP helpers, cx25840, cs3308, cx23888 IR, and optional `altera-ci`.

## Integration Points
Central board policy file for cx23885 probe, DVB frontend setup, analog setup, MPEG encoder GPIO preparation, CI support, and IR interrupt enablement.

## Risks
Large switch statements encode board-specific electrical behavior; wrong GPIO masks can hold tuners/demods in reset or cause interrupt storms. `enable_885_ir` defaults off because some boards are unsafe. Firmware request/release for NetUP Altera setup must handle missing firmware carefully.

## Test/Build Signals
Build validates board constants and optional helper linkage. Runtime signals include correct board autodetection, EEPROM model logs, successful GPIO reset sequences, transport stream capture on configured ports, IR behavior, and NetUP firmware/CI initialization logs.
