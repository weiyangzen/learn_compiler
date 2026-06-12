# Research: sources/linux/drivers/net/wireless/ti/wl12xx/cmd.h

## Purpose
`cmd.h` declares wl12xx-specific firmware command payloads and command helper prototypes for INI/NVS parameter programming and channel switch.

## Important APIs/Data Structures
Important packed structures are `wl1271_general_parms_cmd`, `wl128x_general_parms_cmd`, `wl1271_radio_parms_cmd`, `wl128x_radio_parms_cmd`, `wl1271_ext_radio_parms_cmd`, and `wl12xx_cmd_channel_switch`. It defines test command IDs `TEST_CMD_INI_FILE_RADIO_PARAM`, `TEST_CMD_INI_FILE_GENERAL_PARAM`, and `TEST_CMD_INI_FILE_RF_EXTENDED_PARAM`.

## Control Flow
There is no executable flow. Structure layouts define the binary payloads sent by `cmd.c` through wlcore command APIs.

## Dependencies
It includes `conf.h`, which provides INI/radio parameter types and compensation array sizes. It also relies on wlcore command headers being visible through included local/shared headers.

## Integration Points
`cmd.c` allocates and fills these structures. `main.c` stores command helpers in `wl12xx_ops` for channel switching and calls parameter functions during hardware init.

## Risks
Packed layouts are firmware ABI-sensitive. Padding fields are explicit and must remain aligned with firmware expectations. Wrong test command ID values can make firmware reject or misinterpret payloads.

## Test/Build Signals
Compilation validates structure references. Runtime validation is successful firmware test commands during boot and correct behavior of channel switch commands.
