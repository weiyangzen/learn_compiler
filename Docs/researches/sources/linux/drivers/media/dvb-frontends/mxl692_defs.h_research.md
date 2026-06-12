# Research: sources/linux/drivers/media/dvb-frontends/mxl692_defs.h

## Purpose
This header defines the MaxLinear Eagle/MxL692 firmware protocol ABI: host message sizes, firmware segment limits, opcodes, endian-sensitive payload structures, demod/tuner enums, MPEG output configuration, and status/error-counter layouts.

## Important APIs/Data Structures
Core definitions include `MXL_EAGLE_HOST_MSG_HEADER_SIZE`, firmware size/header constants, packet header sizes, `enum MXL_EAGLE_OPCODE_E` plus `MXL_EAGLE_OPCODE_STRING`, device/demod/power/GPIO/MPEG/QAM/OOB/tuner enums, `struct MXL_EAGLE_HOST_MSG_HEADER_T`, version/XTAL/device-status structs, MPEG output structs, QAM/OOB/ATSC parameter and status structs, error-counter structs, tuner tune/status structs, and smart-antenna message structs.

## Control Flow
The file is declarative. Its opcode ordering drives the switch statements in `mxl692_tx_swap()` and `mxl692_rx_swap()`, the command dispatcher in `mxl692_i2c_writeread()`, and logging through `mxl692_opcode_string()`.

## Dependencies
It depends on kernel integer types and packed-struct support from the including C environment. It is included by `mxl692.c` and should remain synchronized with the firmware image and checksum/message protocol.

## Integration Points
`mxl692.c` uses these definitions to construct firmware messages, validate payload sizes, swap multi-byte fields, parse status/error counters, configure MPEG output and QAM demodulation, tune the tuner, and read firmware/device versions.

## Risks
Firmware ABI drift is the central risk. Opcode numeric order must match firmware expectations and `MXL_EAGLE_OPCODE_STRING` must stay in sync for diagnostics. Some structures are packed while others are not, so layout changes can affect I2C payloads. Duplicate firmware-size macro definitions are harmless but indicate vendor-derived content that should be edited conservatively.

## Test/Build Signals
Build signals include successful compilation of opcode switches and payload `sizeof()` calls. Runtime signals include firmware accepting opcodes, checksum validation passing, status structs decoding sensible lock/SNR/error values, and version reporting sane chip IDs.
