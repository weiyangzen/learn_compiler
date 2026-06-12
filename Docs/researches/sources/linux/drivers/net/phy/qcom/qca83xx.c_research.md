# Research: sources/linux/drivers/net/phy/qcom/qca83xx.c

## Purpose
`qca83xx.c` supports internal PHYs in Qualcomm Atheros QCA8337 and QCA8327 switch devices. It applies revision-specific analog/debug workarounds, handles suspend/resume, exposes ethtool statistics, and shares common AT803x helper logic where appropriate.

## Important APIs/Data Structures
- `qca83xx_hw_stats[]` describes three ethtool counters: idle errors, receive errors, and EEE wake errors.
- `struct qca83xx_priv` stores accumulated 64-bit software counters.
- `qca83xx_config_init()` applies switch-revision-specific debug/MMD writes and sets preferred master mode.
- `qca8327_config_init()` wraps common init with QCA8327 DAC amplitude handling.
- PHY driver entries cover QCA8337, QCA8327-A, and QCA8327-B exact IDs.

## Control Flow
Probe allocates private stats storage. Config-init inspects revision bits from `phydev->dev_flags`, applies waveform/gigabit-clock or EEE/AZ/system-control tweaks for known revisions, and sets `CTL1000_PREFER_MASTER`. QCA8327 init first disables manual DAC amplitude adjustment, then calls the common init. Link-change notification enables the QCA8327 +6 percent DAC adjustment only while running at 100M and clears it otherwise.

Statistics are exposed through get-count/get-strings/get-stats callbacks. Each read pulls from a PHY or MMD register, masks the relevant bits, adds the value to the software accumulator, and returns `U64_MAX` on register read failure. Suspend differs by variant: QCA8337 uses generic suspend plus qca83xx debug-register changes, while QCA8327 avoids PHY suspend and instead modifies BMCR bits before the common suspend tweaks. Resume reinitializes the port, resets it, waits for reset completion, then delays briefly.

## Dependencies
- Uses phylib, ethtool stats helpers, module PHY registration, and shared qcom debug-register helpers.
- Depends on constants and shared structures in `qcom.h`.

## Integration Points
- Registers internal PHY drivers with `PHY_IS_INTERNAL`.
- Consumes switch revision bits passed through `phydev->dev_flags`.
- Exposes ethtool string and statistic callbacks to userspace.
- Reuses qcom common helper functions for debug-register writes and masks.

## Risks
- Revision-specific magic values must match the switch silicon revision; an incorrect `dev_flags` revision can program inappropriate analog settings.
- QCA8327 suspend avoids generic PHY suspend due to reliability issues; changing that path can regress port stability.
- Stats accumulation assumes read-clear or monotonic behavior compatible with repeated additions; read errors surface as `U64_MAX`.
- Link-change DAC amplitude adjustment is speed-sensitive and only safe for QCA8327 variants.

## Test/Build Signals
- Build requires `CONFIG_QCA83XX_PHY` and the shared qcom helper library.
- Runtime coverage should include QCA8337 and both QCA8327 IDs, switch revisions 1/2/4 where available, suspend/resume, 100M link-change DAC behavior, and ethtool stats reads.
