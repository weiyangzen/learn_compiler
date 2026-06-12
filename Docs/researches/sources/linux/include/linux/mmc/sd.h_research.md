# Research: sources/linux/include/linux/mmc/sd.h

## Purpose
This header defines SD memory-card protocol constants: SD-specific command opcodes, application commands, OCR bits, switch-function format, SCR versions, bus widths, switch modes, and erase/discard arguments.

## Important APIs/data structures
- Command macros cover SD relative address, interface condition, voltage switch, address extension, switch function, erase start/end, bus width, SD status, operation condition, SCR read, and extension register single read/write.
- OCR macros include 1.8 V switching request/accept, SDUC support, SDXC power control, and card capacity status.
- SCR macros identify SD specification versions and bus width bits.
- Switch macros define check vs set mode, function group access, and default/high-speed access modes.
- Erase/discard macros provide SD-specific CMD38 argument values.

## Control flow
SD initialization uses the interface-condition and operation-condition constants to identify card compatibility, voltage switching, capacity, and SDUC support. Bus negotiation uses application commands and switch-function constants to select width and speed. Erase paths use SD erase start/end and SD erase/discard argument values.

## Dependencies
The header is standalone and does not include other MMC headers. It is consumed alongside `core.h` request structures and `card.h` SD capability structures.

## Integration points
SD core code maps SCR/SSR/switch responses into `struct sd_scr`, `struct sd_ssr`, and `struct sd_switch_caps` from `card.h`. Host timing and voltage decisions are coordinated with `host.h` capability bits and `mmc_ios` timing/signal-voltage fields.

## Risks
SD command numbers overlap with MMC or application-command contexts, so callers must send APP_CMD where required. OCR and switch bits are protocol-level compatibility gates; wrong interpretation can select unsupported voltage, capacity addressing, or timing modes. SDUC extension addressing introduces additional state in `mmc_command`.

## Test/build signals
Runtime coverage should include SDSC, SDHC, SDXC, and SDUC-capable paths where available; 1.8 V switching; high-speed and UHS switch checks; SCR and SSR parsing; bus-width changes; and erase/discard requests.
