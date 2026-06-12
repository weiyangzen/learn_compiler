# Research: sources/linux/drivers/scsi/qla4xxx/ql4_nvram.h

## Purpose
`ql4_nvram.h` defines the serial EEPROM command constants, bit definitions, chip sizes, address/data widths, and packed EEPROM layout structures used by qla4xxx NVRAM access code. It is the local schema for interpreting persistent adapter configuration on 4010 and 4022-style hardware.

## Important APIs/Data Structures
The header defines FM93C56A/FM93C66A/FM93C86A size constants, command opcodes such as `FM93C56A_READ`, command extension values, address/data bit counts, and Auburn EEPROM signal bits such as `AUBURN_EEPROM_DI`, `AUBURN_EEPROM_DO`, `AUBURN_EEPROM_CS`, and `AUBURN_EEPROM_CLK_RISE`.

Important structures are `struct bios_params`, `struct eeprom_port_cfg`, `struct eeprom_function_cfg`, and `struct eeprom_data`. `struct eeprom_data` is a union with packed layouts for `isp4010` and `isp4022`, covering ASIC identity, version, board ID, serial numbers, external hardware configuration, MAC addresses, MTU and MAC/PHY settings, hash table sizing, boot BIOS parameters, function configuration, OEM space, signatures, and checksums.

## Control Flow
This header has no runtime control flow. Its constants are consumed by `ql4_nvram.c` to select EEPROM size, number of address bits, number of data bits, and bit-banged command sequences. Its packed layout offsets are consumed by initialization code when reading board ID strings and external hardware configuration.

## Dependencies
The header depends on fixed-width integer types such as `u8`, `u16`, `u32`, and `uint16_t`. It is included by the broader qla4xxx driver definitions and used by `ql4_nvram.c` and initialization code that interprets NVRAM contents.

## Integration Points
`ql4_nvram.c` uses the command and signal constants directly for serial reads. `ql4_init.c` indirectly uses the `struct eeprom_data` layout to find `isp4022.boardIdStr` and external hardware configuration offsets. Firmware-start and hardware configuration paths depend on these definitions matching EEPROM contents before applying NVRAM-derived settings to adapter registers.

## Risks
The packed EEPROM layouts are offset-sensitive. Adding padding, changing field widths, or altering reserved sizes can make the driver read the wrong model, MAC, boot, or checksum fields. The header names some constants for FM93C56A even though 4010 and 4022 paths use different capacities and address widths; users must rely on the helper functions in `ql4_nvram.c` rather than hard-coding one chip. The checksum field location differs across the union layouts and must remain aligned with the EEPROM image.

## Test/Build Signals
Build signals include successful compilation of NVRAM access and initialization code. Runtime signals include valid EEPROM checksum, correct board/model string for 4022/4032 adapters, correct external hardware configuration, and sane MAC/boot parameter reads. There are no standalone tests for this header.
