# Research: sources/linux/drivers/media/pci/cx18/cx18-cards.c

## Purpose
This file is the board database for supported CX23418 cards. It describes PCI IDs, connector maps, audio routes, tuner choices, GPIO behavior, DDR timing, I2C probe addresses, and V4L2-visible input metadata.

## Important APIs/Data Structures
The central objects are static `struct cx18_card` instances for Hauppauge HVR-1600 variants, Compro H900, Yuan MPC718, GoTView PCI DVD3, Conexant Raptor PAL, Toshiba Qosmio, and Leadtek boards. `cx18_get_card()` returns a card by index. `cx18_get_input()` and `cx18_get_audio_input()` translate card tables into `struct v4l2_input` and `struct v4l2_audio`.

## Control Flow
At probe time, `cx18-driver.c` calls `cx18_get_card()` during module-option, PCI-ID, and EEPROM-based detection. Once selected, the card's table fields drive memory initialization, GPIO setup, I2C subdevice registration, tuner setup, input counts, and V4L2 capability exposure. Input enumeration helpers validate indexes and fill names, types, audio masks, and standards.

## Dependencies
It depends on `cx18-driver.h`, `cx18-cards.h`, `cx18-av-core.h`, `cx18-i2c.h`, V4L2/tuner constants, and `cs5345` mux constants.

## Integration Points
Card records feed `cx18_process_options()`, `cx18_process_eeprom()`, `cx18_init_struct2()`, `cx18_init_memory()`, `cx18_gpio_init()`, `cx18_i2c_register()`, `cx18_do_s_input()`, and DVB frontend selection. The table is also the source of board comments shown during probe.

## Risks
Most values are hardware-specific and often board-revision-specific. Wrong DDR timing can prevent firmware operation, wrong GPIO reset masks can hold chips in reset, and wrong input/audio mappings can make connectors or radio unusable. Several entries explicitly note experimental guesses.

## Test/Build Signals
Build catches missing structure fields and constants. Runtime validation includes correct card autodetection, stable DDR/firmware initialization, expected `/dev/video*` capabilities, successful tuner/subdevice probing, and correct input/audio enumeration.
