# Research: sources/linux/drivers/net/ethernet/realtek/r8169_firmware.c

## Purpose

This file loads, validates, interprets, applies, and releases Realtek r8169 PHY firmware scripts. The firmware format is a stream of encoded 32-bit PHY actions, optionally wrapped in a header with version, offset, length, and checksum metadata.

## Important APIs/Data Structures

- `enum rtl_fw_opcode` defines the firmware mini-instruction set: PHY reads/writes, OR/AND operations, conditional skips, backward jumps, MDIO target changes, read-count checks, and millisecond delays.
- `struct fw_info` describes the newer firmware container header with magic, version, firmware start, action count, and checksum.
- `rtl_fw_request_firmware()` requests firmware by name, validates format and action ranges, and stores parsed action metadata.
- `rtl_fw_write_firmware()` executes the parsed action stream using callback function pointers from `struct rtl_fw`.
- `rtl_fw_release_firmware()` releases the requested firmware blob.

## Control Flow

- `rtl_fw_request_firmware()` calls `firmware_request_nowarn()`. If loading fails or validation fails, it logs a warning and returns an error.
- `rtl_fw_format_ok()` accepts either header-wrapped firmware with zero magic/checksum validation or raw action streams whose size is a multiple of action size.
- `rtl_fw_data_ok()` scans all actions and rejects invalid opcodes or jumps/skips that would move outside the action array.
- `rtl_fw_write_firmware()` walks actions sequentially, preserving `predata` from reads and `count` of reads, switching between PHY and MAC MCU callbacks on `PHY_MDIO_CHG`, applying conditional skips/jumps, and sleeping for delay actions.
- Release simply calls `release_firmware()` on the stored blob.

## Dependencies

- Depends on Linux firmware loader APIs and delay helpers.
- Depends on `struct rtl_fw` and callback typedefs from `r8169_firmware.h`.
- Uses caller-provided register read/write callbacks tied to r8169 hardware access code outside this file.

## Integration Points

- Linked into the r8169 composite driver through the Realtek Makefile.
- Called by r8169 main or PHY configuration code when a MAC/PHY variant needs an external firmware script.
- Firmware blobs are named by `rtl_fw->fw_name` and stored in the standard kernel firmware search path.

## Risks

- Firmware action streams directly write PHY or MAC MCU registers; validation prevents only malformed control flow, not hardware-inappropriate values.
- Backward jumps can create long loops if firmware uses read-count conditions poorly.
- Header detection depends on `magic` being zero for the wrapped format; malformed raw data can be rejected only by size/opcode/range checks.
- Missing firmware is logged as a warning and returned as an error to the caller, so caller policy determines whether device init continues.

## Test/Build Signals

- Build signal: `CONFIG_R8169` should compile this file into `r8169.o` with firmware loader support selected.
- Firmware signal: valid raw and header-wrapped firmware should parse with populated `rtl_fw->phy_action`.
- Negative signal: invalid checksum, invalid action size, unknown opcode, and out-of-range skip/jump should return `-EINVAL`.
- Runtime signal: applying firmware should call the supplied PHY/MAC MCU read/write callbacks in opcode order.
