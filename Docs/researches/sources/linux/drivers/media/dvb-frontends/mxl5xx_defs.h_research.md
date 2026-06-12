# Research: sources/linux/drivers/media/dvb-frontends/mxl5xx_defs.h

## Purpose
This header provides the Hydra protocol, firmware, demodulator, tuner, transport-stream, SKU, and DiSEqC/FSK definitions used by `mxl5xx.c`. It is the semantic map from Linux driver logic to MaxLinear firmware command IDs, payload layouts, device families, and hardware feature encodings.

## Important APIs/Data Structures
Key definitions include boolean aliases (`enum MXL_BOOL_E`), host command IDs (`enum MXL_HYDRA_HOST_CMD_ID_E`), I2C PLIDs and command/register sizes, MBIN firmware headers (`MBIN_FILE_HEADER_T`, `MBIN_SEGMENT_T`), `BUILD_HYDRA_CMD`, register-field descriptors, SKU types, demod/tuner IDs, broadcast standards, FEC/modulation/rolloff/pilot enums, status structures, MPEG/TS output configuration (`MXL_HYDRA_MPEGOUT_PARAM_T`), device IDs, demod tune payloads (`MXL_HYDRA_DEMOD_PARAM_T`), tuner activation payloads, interrupt/power/RF wakeup payloads, and DiSEqC/FSK types.

## Control Flow
This file is declarative. The closest control-flow primitive is `BUILD_HYDRA_CMD`, which fills a command buffer, applies endian conversion through the implementation-provided `convert_endian`, and copies a typed payload into the firmware command format.

## Dependencies
It depends on basic kernel integer types and on implementation symbols that include it after defining or declaring `convert_endian`. It is paired with `mxl5xx_regs.h` for register addresses and consumed primarily by `mxl5xx.c`.

## Integration Points
`mxl5xx.c` uses these definitions to validate firmware, construct tune/abort/tuner/SKU commands, translate DVB properties into Hydra enumerations, configure TS output, and decode status register blocks. Board-facing callers normally do not include this header directly.

## Risks
Because this file mirrors a vendor firmware ABI, small layout or enum mistakes can break device communication. Some declarations show duplicated entries or fields, which are warning signs for generated or vendor-derived code and should be handled carefully when refactoring. Packed layout is not used for every command struct, so ABI assumptions depend on the C layout matching expected firmware payloads.

## Test/Build Signals
Build signals include successful compilation of `mxl5xx.c` command payload construction and no struct/enum conflicts. Runtime validation comes from firmware accepting commands built with these IDs and payloads, successful SKU configuration, and correct demod lock/stat decoding.
