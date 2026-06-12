# Research: sources/linux/drivers/net/ethernet/sfc/falcon/qt202x_phy.c

## Purpose
This source implements `struct ef4_phy_operations` for AMCC QT202x SFP+/XFP PHYs, including QT2022C2 and QT2025C variants. It handles PHY probing, reset, firmware readiness, firmware identification, mode switching, link polling, loopback/low-power/TX-disable reconfiguration, module EEPROM reads, and QT202x LED control.

## Important APIs/Data Structures
The exported objects are `falcon_qt202x_phy_ops` and `falcon_qt202x_set_led()`. Private state is `struct qt202x_phy_data`, which tracks previous PHY mode, bug-17190 recovery state/timer, and QT2025C firmware version.

Important helpers include `qt2025c_wait_heartbeat()`, `qt2025c_wait_fw_status_good()`, `qt2025c_restart_firmware()`, `qt2025c_wait_reset()`, `qt2025c_firmware_id()`, `qt2025c_bug17190_workaround()`, `qt2025c_select_phy_mode()`, `qt202x_reset_phy()`, `qt202x_phy_probe()`, `qt202x_phy_init()`, `qt202x_phy_poll()`, `qt202x_phy_reconfigure()`, `qt202x_phy_get_link_ksettings()`, `qt202x_phy_remove()`, `qt202x_phy_get_module_info()`, and `qt202x_phy_get_module_eeprom()`.

## Control Flow
Probe allocates `qt202x_phy_data`, records current PHY mode, declares required PMA/PMD, PCS, and PHYXS MMDs, sets MDIO support mode, and advertises supported loopbacks. Init resets the PHY, logs the PHY ID, and for QT2025C logs firmware identity. Reset waits for QT2025C firmware heartbeat/status after hardware reset, or resets PHYXS for QT2022C2, then waits for boot and calls board-specific PHY init.

QT2025C mode selection avoids switching on firmware older than 2.0.1.0, chooses self-configure mode for normal operation and fixed mode for loopback, replays a board-revision-specific MDIO programming sequence, restarts firmware, and waits for readiness. Poll updates link state to 10G full duplex with requested flow control and applies the bug-17190 workaround when needed. Reconfigure selects QT2025C mode and static TX disable behavior, or resets older PHYs when re-enabling TX, then applies generic MDIO loopback settings.

## Dependencies
The file depends on Linux slab, timers, delays, `efx.h`, `mdio_10g.h`, `phy.h`, and `nic.h`. It uses generic MDIO helpers, Falcon board state from `falcon_board()`, PHY type constants, loopback constants, and module EEPROM ethtool types.

## Integration Points
`phy.h` exposes `falcon_qt202x_phy_ops` to board/port probe code. Generic port management calls the operation table for probe, init, reconfigure, poll, remove, ethtool settings, self-test, and module EEPROM access. `mdio_10g.c` supplies shared link, loopback, ethtool, and liveness logic. Board-specific initialization is invoked through `falcon_board(efx)->type->init_phy()`.

## Risks
QT2025C firmware sequencing is timing-sensitive and uses many vendor-specific MDIO magic values; board revision differences are embedded in the sequence. Firmware readiness timeouts can be affected by modules or direct attach cables. The bug-17190 workaround intentionally toggles PMA/PMD loopback after a persistent bad state, which can disturb traffic if the detection is wrong. EEPROM reads use different MMD/register windows by PHY type and trust the requested offset/length loop. Reconfiguration behavior differs significantly between QT2025C and QT2022C2.

## Test/Build Signals
Build signals include successful construction of `falcon_qt202x_phy_ops` and references to shared MDIO helpers. Runtime signals include PHY reset completion, PHY ID and firmware logs, stable link polling, loopback mode operation, TX-disable/low-power behavior, module info and EEPROM reads through ethtool, and MDIO liveness self-test success. Timeout logs from heartbeat or firmware status waits indicate reset/firmware/module problems.
