# Research: sources/linux/drivers/media/dvb-frontends/tda10071_priv.h

## Purpose
`tda10071_priv.h` contains private state, command, firmware, and modulation-code definitions for the TDA10071 DVB-S/S2 driver.

## Important APIs and Data Structures
`struct tda10071_dev` is the driver-private state used by every callback in `tda10071.c`. It embeds `struct dvb_frontend`, stores I2C/regmap handles, command mutex, platform settings, warm/cached status fields, current delivery system, DVBv3 BER, and accumulated DVBv5 counters. `TDA10071_MODCOD[]` maps delivery system, modulation, FEC, and firmware mode byte. `struct tda10071_reg_val_mask` represents masked register writes. `struct tda10071_cmd` stores up to `TDA10071_ARGLEN` firmware command bytes.

## Control Flow
The header itself has no executable flow, but its command constants define the state machine used by the C file: demod init, channel change, MPEG config, tuner init, AGC read, LNB config, DiSEqC operations, firmware version, sleep mode, and BER counter control/update.

## Dependencies
It includes DVB frontend, the public `tda10071.h`, firmware, and regmap headers. It is private to the implementation and should not be used as a board-driver ABI.

## Integration Points
`tda10071.c` includes this header for all driver-private operations. The MODCOD table is central to `.set_frontend` and `.get_frontend`, while command IDs are shared by init, tune, statistics, LNB, and DiSEqC paths.

## Risks
The MODCOD table is static in a header, so including it in multiple C files would duplicate storage; currently it is only intended for the one implementation. Missing MODCOD entries directly reject valid-looking frontend requests. Command length is fixed at 30 bytes, so future firmware commands must stay within the buffer or add validation.

## Test and Build Signals
Build validation should ensure only the intended C file includes the private header. Runtime coverage should exercise every MODCOD class used by DVB-S and DVB-S2, plus command paths for firmware version, tune, LNB voltage/tone, DiSEqC, and BER update.
