# Research: sources/linux/drivers/net/phy/marvell-88q2xxx.c

## Purpose
`marvell-88q2xxx.c` supports Marvell 88Q2110 and 88Q2220 automotive 100BASE-T1/1000BASE-T1 PHYs. It implements revision-specific initialization sequences, vendor link status handling, BASE-T1 autonegotiation, master/slave state reporting, SQI, interrupts, suspend/resume, hwmon temperature support, LED offload, and 88Q2220 cable testing.

## Important APIs and Data Structures
- `struct mv88q2xxx_priv` currently stores whether LED0 should be used as an LED rather than TX enable.
- `struct mmd_val` and multiple `mv88q*_init_seq*[]` arrays encode vendor-provided MMD write sequences for 88Q2110 and 88Q2220 revisions B0/B1/B2.
- `mv88q2xxx_driver[]` has separate entries for `MARVELL_PHY_ID_88Q2110` and `MARVELL_PHY_ID_88Q2220`.
- Link reading uses vendor AN and PCS status registers because standard PMA/PMD status is incomplete or unavailable.
- Optional hwmon support registers a temperature sensor with input, max threshold, and alarm.
- LED hardware control maps a small netdev trigger set to `MDIO_MMD_PCS_MV_LED_FUNC_CTRL` fields for LED0/TX_ENABLE and GPIO LED indices.

## Control Flow
- Probe allocates private data, parses optional OF `leds` children to decide LED0/TX_ENABLE behavior, and registers hwmon if enabled.
- Common config marks `phydev->pma_extable = MDIO_PMA_EXTABLE_BT1`, configures interrupt output drive when IRQ is valid, disables TX-disable behavior on LED0 when requested, and re-enables temperature sensing.
- 88Q2110 and 88Q2220 config paths run revision-specific MMD write sequences with required sleeps, then call the common config.
- `mv88q2xxx_config_aneg()` delegates to generic C45 configuration, then soft-resets the PHY. Soft reset has extra DCL reset handling when autonegotiation is enabled or speed is 1000.
- `mv88q2xxx_read_status()` first determines negotiated speed under autonegotiation, reads link through vendor 100M or 1000M status paths, reads LPA and BASE-T1 generic status, reads master/slave state, then resolves link mode.
- 1000BASE-T1 link read checks local and remote receiver status and handles latched-low status differently for polling versus interrupt mode. 100BASE-T1 link read similarly distinguishes realtime interrupt mode from latched polling mode.
- Interrupt handling acknowledges 100BT1-specific status before general 1000BT1 GPIO interrupt status, then triggers phylib on link events.
- Cable testing for 88Q2220 writes TDR offsets and control registers, waits 500 ms, reads status, resets the TDR block, and reports open/short/OK/unspecified with distance in centimeters.

## Dependencies
- Marvell PHY ID definitions from `linux/marvell_phy.h`.
- C45 phylib BASE-T1 helpers, generic loopback, autonegotiation, LPA, and PMA ability helpers.
- Ettool netlink cable-test APIs and phylib LED/SQI callbacks.
- Optional `CONFIG_HWMON` support for temperature reporting and threshold writes.
- Optional `CONFIG_OF_MDIO` for LED child-node parsing.

## Integration Points
- Supports both polling and interrupt link detection, with different register-read strategies to preserve latched link-down behavior in polling mode.
- Exposes temperature data through hwmon when compiled in.
- Exposes cable testing only on 88Q2220 via `PHY_POLL_CABLE_TEST`.
- Exposes LED offload for configured LED indices and lets device tree reserve LED0 as LED instead of TX enable.
- Integrates with ethtool SQI and BASE-T1 master/slave reporting.

## Risks
- Initialization is dominated by undocumented or vendor-guide register sequences; wrong revision detection or sequence edits can break links.
- Standard C45 ability/status registers are incomplete, so replacing vendor reads with generic reads would lose behavior.
- Interrupt acknowledgment order matters for 100BT1 general interrupts nested under 1000BT1 status.
- Temperature conversion uses an offset formula `(raw - 75) * 1000`; threshold writes clamp and repack values into vendor bitfields.
- Cable-test completion assumes the vendor API's 500 ms duration and returns `-ETIMEDOUT` if status is not off.

## Test and Build Signals
- Build with and without `CONFIG_HWMON` and `CONFIG_OF_MDIO`.
- Hardware validation should cover 88Q2110 and each 88Q2220 revision, autonegotiated and forced 100/1000BASE-T1, polling and interrupt link paths, master/slave state, SQI reads, suspend/resume interrupt restoration, hwmon reads/writes/alarms, LED trigger programming, and TDR cable-test outcomes.
