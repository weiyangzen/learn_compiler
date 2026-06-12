# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_security.h

## Purpose
Defines security algorithms, key/PN structures, security private state, encryption/decryption helpers, MIC/BIP helpers, and macros for selecting encryption and IV/ICV lengths.

## Important APIs/Data Structures
Algorithm constants include no privacy, WEP40, TKIP, AES, WEP104, SMS4, and BIP. `union pn48` stores packet numbers with endian-specific byte access. `union Keytype`, `struct rt_pmkid_list`, `struct security_priv`, and `struct mic_data` are central. Macros include `GET_ENCRY_ALGO`, `SET_ICE_IV_LEN`, and `GET_TKIP_PN`. APIs include `security_type_str`, `omac1_aes_128`, TKIP MIC routines, AES/TKIP/WEP encrypt/decrypt, `rtw_BIP_verify`, WEP key restore, and TKIP countermeasure handling.

## Control Flow
MLME/ioctl code configures authentication and keys in `security_priv`. TX selects encryption algorithm and IV/ICV length, fills IV/PN, and encrypts if software encryption is enabled. RX validates/decrypts frames, verifies BIP for protected management, and handles TKIP MIC countermeasures.

## Dependencies
Includes `<crypto/arc4.h>` and uses constants from `ieee80211.h` such as BIP key IDs and WPS length. Station keys are stored in `sta_info.h` using the same `Keytype` and `pn48`.

## Integration Points
Integrated with `rtw_xmit.h` IV generation, `rtw_recv.h` decrypt paths, AP key setters, command key installation, CAM programming in MLME extension, and ioctl authentication setters.

## Risks
Security code is high risk: PN ordering, key index, IV/ICV length, MIC calculation, and countermeasure timing must be correct. Software/hardware decrypt flags must not disagree. Legacy WEP/TKIP support increases complexity.

## Test/Build Signals
Runtime signals include WEP/WPA/WPA2 association, group and pairwise key install, encrypted TX/RX, TKIP MIC failure handling, BIP verification, and no replay/PN regressions.
