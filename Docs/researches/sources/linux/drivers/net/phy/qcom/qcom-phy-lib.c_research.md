# Research: sources/linux/drivers/net/phy/qcom/qcom-phy-lib.c

## Purpose
`qcom-phy-lib.c` provides shared Qualcomm/Atheros PHY helper functions used by AT803x, QCA807x, QCA808x, and QCA83xx drivers. It centralizes debug-register access, Wake-on-LAN programming, interrupt handling, status decoding, MDIX configuration, downshift tunables, cable diagnostics, LED register control, and hardware counter handling.

## Important APIs/Data Structures
- Debug-register helpers `at803x_debug_reg_read()`, `at803x_debug_reg_mask()`, and `at803x_debug_reg_write()` access the indirect debug register pair.
- WoL helpers `at803x_set_wol()`, `at8031_set_wol()`, and `at803x_get_wol()` program MAC address registers, interrupt enable bits, and AR8031 1588 WoL control.
- Interrupt helpers `at803x_ack_interrupt()`, `at803x_config_intr()`, and `at803x_handle_interrupt()` manage shared AT803x-style interrupt registers.
- Status and negotiation helpers include `at803x_read_specific_status()`, `at803x_config_mdix()`, `at803x_prepare_config_aneg()`, and `at803x_read_status()`.
- Cable-test helpers include AT803x CDT start/wait/fault-length and QCA808x four-pair status translation.
- LED helpers operate on QCA808x-style force/control registers.
- Counter helpers configure read-clear counters and accumulate `struct qcom_phy_hw_stats`.

## Control Flow
Shared status reading updates generic link state, reads LPA, decodes the PHY-specific status register with a caller-supplied speed mask, and resolves pause when autonegotiation completed. MDIX changes use `phy_modify_changed()` and trigger `phy_init_hw()` or a soft reset through the calling path when needed. WoL writes the attached netdev MAC address into three MMD registers, toggles WoL interrupt enablement, clears status, and triggers the PHY state machine if other enabled interrupts were pending.

Cable-test helpers start CDT, poll for completion, read result registers, translate per-pair result codes into ethtool cable-test result constants, and report optional fault length. LED helpers clear force mode for hardware control, read force status, force on/off brightness, or force default 4Hz blink. Counter helpers enable CRC and read-clear behavior, then read 16/32-bit hardware counters and accumulate them into 64-bit software totals.

## Dependencies
- Uses phylib, ethtool netlink cable-test reporting, netdevice/etherdevice helpers, and MMD/Clause 22 register accessors.
- Depends on register definitions and data structures from `qcom.h`.
- Exports all shared functions with `EXPORT_SYMBOL_GPL()` for the per-family qcom PHY modules.

## Integration Points
- Called directly by `at803x.c`, `qca807x.c`, `qca808x.c`, and `qca83xx.c`.
- Integrates with ethtool WoL, tunables, cable-test, LED hardware control, and PHY statistics APIs.
- Provides common interrupt and status callbacks assigned in several `struct phy_driver` tables.

## Risks
- The indirect debug register access sequence must not be interleaved incorrectly on a shared PHY; callers rely on phylib/MDIO serialization.
- WoL setup requires a valid attached netdev and Ethernet address.
- The QCA808x cable-test result translation includes many cross-short encodings; missing cases produce unspecified results.
- LED helper semantics assume QCA808x/QCA807x compatible force-control fields.
- Counter accumulation relies on read-clear configuration; disabling that changes stats semantics.

## Test/Build Signals
- Build requires `CONFIG_QCOM_NET_PHYLIB` and all users must select it.
- Runtime coverage should exercise shared interrupt callbacks, WoL set/get, downshift tunables, MDIX changes, AT803x and QCA808x cable tests, LED brightness/blink/hardware control, and stats update/get paths through each concrete driver.
