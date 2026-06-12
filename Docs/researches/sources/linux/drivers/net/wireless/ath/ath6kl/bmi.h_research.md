# Research: sources/linux/drivers/net/wireless/ath/ath6kl/bmi.h

## Purpose
This header defines the ath6kl Bootloader Messaging Interface command protocol, target-info structure, host-interest helper macros, and public BMI function prototypes.

## Important APIs/Data Structures
- Command IDs include `BMI_DONE`, memory read/write, execute, set app start, SOC register read/write, target-info query, ROM patch operations, LZ stream start, and LZ data.
- `TARGET_VERSION_SENTINAL`, `TARGET_TYPE_AR6003`, and `TARGET_TYPE_AR6004` identify target-info formats and supported target families.
- `BMI_COMMUNICATION_TIMEOUT` documents the command timeout in milliseconds.
- `struct ath6kl_bmi_target_info` is the packed target response with byte count, version, and type.
- `ath6kl_bmi_write_hi32()` and `ath6kl_bmi_read_hi32()` are typed helpers for reading/writing 32-bit host-interest items through BMI.
- Function prototypes expose BMI lifecycle, memory/register operations, execution, LZ streaming, and fast download.

## Control Flow
The header contains protocol documentation rather than executable control flow. It describes request and response layouts that `bmi.c` serializes. The helper macros resolve a host-interest address, convert data to or from little endian, and call the generic BMI memory read/write routines.

## Dependencies
It depends on `struct ath6kl`, host-interest address helpers, `HI_ITEM()` identifiers, Linux integer/endian types, and the target bootloader's mailbox BMI protocol.

## Integration Points
- Included by ath6kl initialization and firmware-loading code that needs BMI access.
- Shared between `bmi.c` and code that writes firmware configuration values before boot.
- The target type constants connect BMI identity discovery to hardware-parameter selection in core initialization.
- LZ and fast-download prototypes expose the preferred firmware download path.

## Risks
- Command numbers and request layouts are ABI with the target bootloader; changing them breaks boot.
- The sentinel spelling is fixed in code as `TARGET_VERSION_SENTINAL`; renaming without compatibility updates breaks users.
- Host-interest helper macros assume 32-bit values and little-endian firmware representation.
- Packed target-info layout must match firmware exactly, including byte-count compatibility handling.

## Test/Build Signals
- Build coverage catches prototype drift between callers and `bmi.c`.
- Runtime signals include successful BMI target info reads, host-interest writes, firmware image download, and clean transition after `BMI_DONE`.
- Compatibility tests should include old target-info responses and newer sentinel/byte-count responses.
