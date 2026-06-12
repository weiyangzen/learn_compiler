# Research: sources/linux/drivers/media/pci/saa7164/saa7164-cards.c

## Purpose

This file contains SAA7164 board metadata, PCI subsystem ID mapping, board listing, GPIO reset setup, Hauppauge EEPROM parsing, and helper functions that translate virtual I2C bus/address pairs into firmware unit IDs and register address lengths. It is the board-identity and hardware-topology table for supported SAA7164 cards.

## Important APIs and data structures

- `saa7164_boards[]` maps board enum values to names, chip revisions, port types, and up to `SAA7164_MAX_UNITS` firmware units.
- Each `struct saa7164_unit` entry records firmware unit ID, unit type, display name, virtual I2C bus number, I2C address, and register length.
- `saa7164_subids[]` maps PCI subsystem vendor/device IDs to board enum values.
- `saa7164_card_list()` prints valid `card=<n>` override choices.
- `saa7164_gpio_setup()` toggles bridge GPIOs used to reset demodulators.
- `saa7164_i2caddr_to_unitid()` and `saa7164_i2caddr_to_reglen()` support virtual I2C tunneling through firmware.

## Control flow

During probe, core code uses PCI subsystem IDs and optional module parameters to select `dev->board` from `saa7164_subids[]` and `saa7164_boards[]`. If no board is known, `saa7164_card_list()` prints troubleshooting information and valid card IDs.

After firmware and I2C initialization, `saa7164_gpio_setup()` resets demodulators for supported Hauppauge boards by clearing GPIO bits 2 and 3, waiting, then setting them. `saa7164_card_setup()` optionally reads EEPROM through the API layer and dispatches to `hauppauge_eeprom()` for model logging and basic model validation.

Virtual I2C operations call `saa7164_i2caddr_to_unitid()` and `saa7164_i2caddr_to_reglen()` to find the firmware processing unit and register width matching the kernel-visible I2C bus/address.

## Dependencies

The file includes Linux init/module/PCI/delay APIs and `saa7164.h`. It depends on the API GPIO and EEPROM helpers, the TV EEPROM parser, board enum/unit definitions, virtual I2C bus numbering, and firmware unit type constants.

## Integration points

- Probe/core code consumes `saa7164_boards`, `saa7164_bcount`, `saa7164_subids`, and `saa7164_idcount`.
- `saa7164-api.c` depends on the I2C translation helpers for register-access commands.
- Board setup uses `saa7164_api_read_eeprom()`, `saa7164_api_set_gpiobit()`, and `saa7164_api_clear_gpiobit()`.
- Tuner/demod subdrivers depend on accurate virtual I2C mapping from these tables.

## Risks

- Wrong board metadata can route virtual I2C transactions to the wrong firmware unit or use the wrong register length.
- Unknown boards may need manual `card=<n>` selection; using a close but incorrect board entry can mis-reset or misconfigure hardware.
- GPIO reset assumptions are grouped across multiple board variants and depend on board-specific wiring comments staying accurate.
- `saa7164_card_setup()` uses a static EEPROM buffer and only reads if I2C bus zero initialized successfully.

## Test/build signals

Build signals include successful compilation of board tables and exported counts. Runtime signals include correct subsystem ID matching, card list output for unknown devices, successful EEPROM read/model log for Hauppauge boards, GPIO reset command success, and working virtual I2C access to all tuner and demod units declared for the selected board.
