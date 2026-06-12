# Research: sources/linux/drivers/net/phy/linkmode.c

## Purpose
`linkmode.c` provides exported helpers for pause-frame advertisement and resolution using ethtool link-mode bitmaps. It is shared support code rather than a hardware driver.

## Important APIs and Data Structures
- `linkmode_resolve_pause()` takes local and partner advertised link-mode bitmaps and returns resolved TX/RX pause booleans.
- `linkmode_set_pause()` writes `ETHTOOL_LINK_MODE_Pause_BIT` and `ETHTOOL_LINK_MODE_Asym_Pause_BIT` in an advertisement bitmap from requested TX/RX pause capabilities.
- Both functions are exported with `EXPORT_SYMBOL_GPL`.
- Internally, `linkmode_resolve_pause()` uses a temporary `__ETHTOOL_DECLARE_LINK_MODE_MASK(m)` to compute common advertised pause bits.

## Control Flow
- Pause resolution intersects local and partner advertisement. If both advertise symmetric pause, TX and RX pause are enabled. If only the asymmetric common bit remains, TX is enabled when the partner advertised Pause and RX is enabled when the local side advertised Pause. Otherwise both are disabled.
- Pause advertisement setting maps ethtool-style booleans to IEEE Pause/AsymDir bits: RX controls Pause, and `rx ^ tx` controls Asym_Pause.
- The file includes comments documenting the non-intuitive cases where ethtool TX/RX intent cannot always be represented unambiguously by Pause/AsymDir advertisements.

## Dependencies
- `linux/linkmode.h` for bitmap helpers and link-mode bit definitions.
- Ettool link-mode constants for Pause and Asym_Pause.

## Integration Points
- PHY and MAC code can call these helpers when configuring or resolving advertised pause capabilities.
- `phy_resolve_aneg_pause()` and related phylib logic depend on the same IEEE pause semantics represented here.

## Risks
- The TX/RX to Pause/AsymDir mapping is inherently lossy for some desired combinations, as documented in the file.
- Callers must provide valid link-mode bitmaps with Pause and Asym_Pause bits already reflecting the negotiated advertisement state.
- The helpers only address flow-control pause semantics, not speed/duplex or PFC-style flow control.

## Test and Build Signals
- Build signal is successful compilation and GPL symbol export.
- Behavioral tests should cover all documented combinations of local/partner Pause and Asym_Pause bits, plus `linkmode_set_pause()` for four TX/RX boolean combinations.
