# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx-host.c

## Purpose

This file implements the MxL862xx firmware host transport over MDIO clause 45 vendor registers. It handles command issuing, busy polling, CRC-6 protection for control/length registers, CRC-16 protection for payload data, data window paging, reset, and CRC-error shutdown work.

## Important APIs and Data Structures

- `mxl862xx_api_wrap()` is the main transport wrapper for firmware API commands.
- `mxl862xx_reset()` issues a software reset command through control and length registers.
- `mxl862xx_host_init()` and `mxl862xx_host_shutdown()` initialize/cancel CRC error work.
- CRC helpers include `mxl862xx_crc6()`, `mxl862xx_crc6_encode()`, and `mxl862xx_crc6_verify()`.
- Command helpers include `mxl862xx_issue_cmd()`, `mxl862xx_send_cmd()`, `mxl862xx_set_data()`, `mxl862xx_get_data()`, and `mxl862xx_rst_data()`.
- Low-level register helpers use `__mdiodev_c45_read()` and `__mdiodev_c45_write()` against `MDIO_MMD_VEND1`.

## Control Flow

`mxl862xx_api_wrap()` locks the MDIO bus, waits for idle, optionally resets the data window if the payload contains enough zero words, computes a CRC-16 over the outgoing payload, writes payload words plus CRC through the MMD data window, paging with `SET_DATA` commands when needed, issues the requested firmware command, and optionally reads response words back with `GET_DATA` paging. Read responses are CRC-16 verified before returning the firmware command result.

`mxl862xx_issue_cmd()` encodes CRC-6 into the control and length registers, writes length then control, polls the busy bit clear, reads both registers back, verifies response CRC-6, and returns the signed firmware result. CRC mismatch or firmware CRC error codes schedule work that closes all CPU-port conduits. `mxl862xx_reset()` writes zero length and the reset command while holding the MDIO lock.

## Dependencies

The file depends on Linux bit, CRC16, polling, MDIO, DSA, mutex, workqueue, and RTNL APIs. It includes `mxl862xx.h` and `mxl862xx-host.h`. It uses fields in `struct mxl862xx_priv`, including `mdiodev`, `ds`, `flags`, and `crc_err_work`.

## Integration Points

Core MxL862xx DSA operations call `mxl862xx_api_wrap()` with command IDs from `mxl862xx-cmd.h` and payload structures from `mxl862xx-api.h`. Driver probe/remove paths call host init/shutdown. Reset paths call `mxl862xx_reset()`. DSA port shutdown is triggered on detected MDIO CRC errors.

## Risks

The transport is ABI-sensitive: CRC-6 bit placement, signed firmware return extraction, CRC-16 packing for odd payload sizes, and data window paging must match firmware exactly. MMD register constants are duplicated with `mxl862xx-cmd.h`. CRC error work closes conduits asynchronously and must avoid repeated scheduling through `MXL862XX_FLAG_CRC_ERR`. Skipping zero writes after `RST_DATA` assumes both firmware buffer and MMD data registers are cleared.

## Test and Build Signals

Build requires CRC16 and DSA dependencies selected by Kconfig. Runtime signals include successful firmware version reads, MAC/bridge/VLAN API commands, large payload commands that cross the data window size, odd-sized payload commands, reset behavior, and deliberate CRC error injection showing conduit shutdown and `-EIO` returns.
