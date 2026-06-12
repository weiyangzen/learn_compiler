# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.h

## Purpose
`hns_dsaf_xgmac.h` provides small XGMAC-specific constants used by the HNS DSAF 10G MAC implementation. It defines the register dump length and LF/RF insertion modes.

## Important APIs/Data Structures
The header defines `HNS_XGMAC_DUMP_NUM` as `214`, `HNS_XGMAC_NO_LF_RF_INSERT` as `0x0`, and `HNS_XGMAC_LF_INSERT` as `0x2`. It declares no structs or functions.

## Control Flow
There is no executable control flow. The constants guide XGMAC enable/disable behavior and ethtool register dump sizing in `hns_dsaf_xgmac.c`.

## Dependencies
The header has no external includes. It is included by the XGMAC implementation alongside the DSAF register and MAC headers.

## Integration Points
`HNS_XGMAC_DUMP_NUM` is returned by the XGMAC register-count callback and must match `hns_xgmac_get_regs()`. LF/RF insertion constants are used when enabling or disabling XGMAC TX/RX, allowing disable to insert local fault signaling.

## Risks
Because this file is tiny, the main risk is constant drift: changing the dump count without changing the dump implementation corrupts ethtool buffer expectations, and changing LF insertion values without hardware documentation can alter link-fault behavior.

## Test/Build Signals
Compile-time validation is simple include/use checking. Runtime signals are successful ethtool register dumps of exactly 214 words and expected LF/no-LF behavior when XGMAC ports are disabled or enabled.
