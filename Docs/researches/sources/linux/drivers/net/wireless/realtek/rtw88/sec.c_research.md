# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sec.c

## Purpose
This file manages the rtw88 hardware security CAM: finding free CAM slots, writing pairwise/group keys into hardware, clearing entries, backing up used CAM IDs, and enabling the MAC security engine.

## Important APIs/Data Structures
- `rtw_sec_get_free_cam()` chooses the next free CAM slot, skipping the first four entries when default-key search is enabled.
- `rtw_sec_write_cam()` fills `struct rtw_cam_entry`, sets the CAM bitmap, and writes the eight CAM words through security command/data registers.
- `rtw_sec_clear_cam()` invalidates a CAM entry and writes zero to the hardware entry.
- `rtw_sec_cam_pg_backup()` exports up to `MAX_PG_CAM_BACKUP_NUM` used CAM indices.
- `rtw_sec_enable_sec_engine()` enables security engine bits in `REG_CR` and `RTW_SEC_CONFIG`.

## Control Flow
Key installation calls find/select a CAM ID, then `rtw_sec_write_cam()` writes entry words from high index to low index. Word 0 contains key index, cipher type, group/valid flags, and first two address bytes; word 1 contains the remaining address bytes; words 2-5 contain key material; words 6-7 are zero. Clearing removes bitmap/state and writes an invalid first word. Engine enable sets default-key search, enables MAC security, and configures TX/RX encryption/decryption and default-key lookup.

## Dependencies
The file depends on `main.h`, `sec.h`, `reg.h`, mac80211 station/key structures, rtw88 register accessors, CAM bitmap state in `struct rtw_sec_desc`, and cipher type constants supplied by callers.

## Integration Points
mac80211 key add/remove paths call into these helpers through rtw88 core code. TX descriptor security type selection in `tx.c` must agree with CAM programming. WoW security setup also iterates keys and depends on correct hardware key typing.

## Risks
CAM index management is critical: default-key search reserves slots 0-3 for group keys, so pairwise keys must avoid them. Incorrect cipher type, address selection, or key byte order can cause decryption failures. `rtw_sec_clear_cam()` only clears the first hardware word, relying on invalidation rather than wiping all key material.

## Test/Build Signals
Signals include successful association with WEP/TKIP/CCMP networks, group and pairwise key install/remove, no CAM exhaustion under expected station counts, and encrypted TX/RX working after security engine enable.
