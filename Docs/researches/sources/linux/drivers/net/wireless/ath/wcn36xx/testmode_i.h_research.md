# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/testmode_i.h

## Purpose
`testmode_i.h` contains WCN36XX internal nl80211 testmode constants. It defines the accepted attribute IDs, maximum binary payload size, and the PTT command selector used by `testmode.c`.

## Important APIs and Data Structures
- `WCN36XX_TM_DATA_MAX_LEN` caps the binary testmode data attribute at 5000 bytes.
- `enum wcn36xx_tm_attr` defines invalid, command, data, after-last, and max attribute IDs.
- `WCN36XX_TM_CMD_PTT` is the only supported command handled by the implementation.

## Control Flow
- `testmode.c` uses `WCN36XX_TM_ATTR_MAX` to size the attribute table and parse results.
- Incoming netlink payloads must provide `WCN36XX_TM_ATTR_CMD`; PTT commands additionally require `WCN36XX_TM_ATTR_DATA`.
- Unsupported command IDs are rejected before any SMD forwarding occurs.

## Dependencies
- This header is standalone and relies only on C preprocessor/enumeration semantics.
- Its constants are consumed by netlink policy definitions and command dispatch in `testmode.c`.

## Integration Points
- Userspace testmode tooling must use the same attribute IDs and command ID.
- `testmode.c` uses the maximum length in `nla_policy` to bound accepted binary data.
- `testmode.h` defines the FTM payload layout that travels inside the data attribute identified here.

## Risks
- Changing attribute numeric values would break userspace tools.
- Increasing `WCN36XX_TM_DATA_MAX_LEN` without checking SMD/HAL buffer sizes could permit payloads that cannot be forwarded safely.
- Adding new command IDs requires explicit handling in `wcn36xx_tm_cmd()` or callers will receive `-EOPNOTSUPP`.

## Test and Build Signals
- Build signal is simple include correctness through `testmode.c`.
- Runtime signal is netlink policy behavior: oversize data should be rejected, missing required attributes should return `-EINVAL`, and command `3` should dispatch to PTT handling.
