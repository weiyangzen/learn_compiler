# Research: sources/linux/drivers/usb/typec/tcpm/tcpci_maxim.h

## Purpose
This header defines Maxim TCPCI vendor registers, contaminant-detection state, the Maxim chip wrapper, low-level register helpers, and the contaminant detection API.

## Important APIs/Data Structures
- Vendor register macros cover CC status, FLADC, CC control, ADC control, low-power/current-source selection, comparator enable, and dry-detection parameters.
- `enum contamiant_state` tracks `NOT_DETECTED`, `DETECTED`, and `SINK` contaminant states.
- `struct max_tcpci_chip` embeds `struct tcpci_data`, generic `struct tcpci` pointer, I2C/device pointers, TCPM port, contaminant state, VCONN swap veto flag, and VBUS regulator.
- Inline helpers `max_tcpci_read16/write16/read8/write8()` wrap raw regmap access.
- `max_contaminant_is_contaminant()` is declared for use by the Maxim TCPCI core.

## Control Flow
There is no standalone control flow. The Maxim core and `maxim_contaminant.c` use the definitions to read/write vendor registers and decide whether CC handling should be intercepted.

## Dependencies
The header relies on TCPCI, TCPM, regmap, I2C, regulator, and bitfield definitions being included by consumers. It is private to the Maxim TCPCI module.

## Integration Points
`maxim_contaminant.c` uses the wrapper and helper functions directly, and the Maxim TCPCI core uses `struct max_tcpci_chip` to combine generic TCPCI data with Maxim-specific power and contaminant state.

## Risks
The enum name is misspelled as `contamiant_state`; it is consistent internally but easy to misuse. Raw regmap reads/writes do not perform endian conversion in the inline helpers, so callers must know the register's byte ordering. Vendor bit definitions must match the specific Maxim TCPC generation.

## Test/Build Signals
Build signals are successful compilation of the Maxim composite module. Runtime validation should verify contaminant state transitions, vendor ADC/comparator register access, VBUS regulator paths, and any VCONN swap veto logic in the core.
