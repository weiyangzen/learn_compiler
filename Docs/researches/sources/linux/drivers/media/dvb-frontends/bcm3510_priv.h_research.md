# Research: sources/linux/drivers/media/dvb-frontends/bcm3510_priv.h

## Purpose
`bcm3510_priv.h` defines the private register bitfields, log macros, firmware defaults, and packed Host Access Buffer command/response layouts for `bcm3510.c`. It is the protocol map between the Linux driver and the BCM3510 acquisition processor firmware.

## Important APIs/Data Structures
- `bcm3510_register_value` is a union over one raw byte with named bitfield views for AP/HAB control, memory address/data, JDEC, revision, BER control, and tuner-control registers.
- HAB command IDs and message IDs cover version, acquire, special symbol/IF settings, auto reacquire, RF AGC, auto inversion, BERT, tri-state, tune, status, and RF bandwidth.
- Packed command structs include `bcm3510_hab_cmd_get_version_info`, external/internal acquire, set symbol rate/IF, auto reacquire, set AGC, auto inversion, BERT control, tri-state, tuner control/data pairs, tune, and `status1`/`status2` responses.
- `BCM3510_DEF_*` constants define expected firmware script/config/demod versions.
- `BITS_1` through `BITS_8` encode tuner serial-control field widths inside `bcm3510_hab_cmd_tune_ctrl_data_pair`.

## Control Flow
The header has no executable flow, but its layouts drive all HAB command construction and parsing. `bcm3510.c` writes `bcm3510_register_value` fields before calling register helpers, fills packed command structs before `bcm3510_do_hab_cmd()`, and decodes cached status structs into DVB frontend status and statistics.

## Dependencies
The file relies on kernel integer types and compiler support for `__attribute__((packed))`. It is intended to be included after kernel headers that define `u8` and logging APIs. Its structures must match firmware byte layout exactly because `bcm3510.c` casts them directly to `u8 *`.

## Integration Points
Only the BCM3510 driver should include this private header. It bridges firmware files, HAB transport, AP reset/status registers, tuner command emission, and DVB status reporting. The public board API remains in `bcm3510.h`.

## Risks
Packed C bitfields are compiler- and endian-sensitive; the driver assumes the target layout matches the hardware protocol. The source contains apparent textual defects, including modulation `#define` lines with `=` tokens and a duplicated `struct bcm3510_hab_cmd_set_if_freq_not_listed` line, which are build risks in this snapshot. Direct casts of packed structs to byte buffers require strict size/layout stability. Incorrect status field definitions would corrupt lock/BER/SNR reporting.

## Test/Build Signals
The strongest signal is compiling `bcm3510.c` with this header under the target kernel compiler. Runtime validation should compare firmware version bytes, successful HAB acquire/status responses, and expected lock/statistics behavior across VSB and QAM modes.
