# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sec.h

## Purpose
This header defines rtw88 security CAM register addresses, command/configuration bits, constants for default-key slots and entry address shifting, and prototypes for security CAM operations.

## Important APIs/Data Structures
- Register constants include `RTW_SEC_CMD_REG`, `RTW_SEC_WRITE_REG`, `RTW_SEC_READ_REG`, and `RTW_SEC_CONFIG`.
- Command bits include write enable, clear, and polling flags.
- Config bits enable TX/RX encryption/decryption and default-key use for unicast/broadcast.
- `RTW_SEC_ENGINE_EN` is the `REG_CR` bit that enables the security engine.
- Prototypes expose CAM allocation, write, clear, backup, and engine-enable functions.

## Control Flow
The header contains no runtime flow. `sec.c` uses the constants to program CAM entries and enable security features.

## Dependencies
The header expects rtw88 core types such as `struct rtw_dev`, `struct rtw_sec_desc`, `struct ieee80211_sta`, and `struct ieee80211_key_conf` to be available through including code.

## Integration Points
Common key-management code includes this header to access CAM helpers. TX, RX, and WoW behavior depends indirectly on the hardware security state configured through these declarations.

## Risks
Register and bit definitions are hardware ABI. Incorrect masks would silently disable encryption/decryption or corrupt CAM programming. `RTW_SEC_DEFAULT_KEY_NUM` must match hardware default-key CAM behavior.

## Test/Build Signals
Signals include successful compilation of security helpers and runtime encrypted traffic across supported ciphers, with default-key search enabled and no security-engine register regressions.
