# Research: sources/linux/drivers/net/phy/phy.c

## Purpose
`phy.c` is the runtime control surface for configured PHY devices. It owns the phylib delayed-work state machine, link up/down notification, ioctl and ethtool operations, autonegotiation start/restart, interrupt handling, cable tests, loopback, EEE, Wake-on-LAN delegation, and helper wrappers used by net drivers.

## Important APIs/Data Structures
- `struct phy_device`: carries state (`PHY_DOWN`, `PHY_READY`, `PHY_UP`, `PHY_RUNNING`, `PHY_NOLINK`, `PHY_CABLETEST`, `PHY_HALTED`, `PHY_ERROR`), link settings, locks, driver callbacks, delayed work, IRQ fields, EEE config, and attached netdev.
- `enum phy_state_work`: tells post-state-machine code whether to start autonegotiation or suspend outside the lock.
- Public APIs include `phy_start()`, `phy_stop()`, `phy_start_aneg()`, `phy_config_aneg()`, `phy_trigger_machine()`, `phy_request_interrupt()`, `phy_free_interrupt()`, `phy_loopback()`, `phy_ethtool_*()`, `phy_mii_ioctl()`, `phy_speed_down()`, and `phy_speed_up()`.
- Driver callbacks used heavily include `config_aneg`, `read_status`, `aneg_done`, `config_intr`, `handle_interrupt`, statistics callbacks, PLCA callbacks, cable-test callbacks, EEE helpers, and WoL callbacks.

## Control Flow
The state machine is scheduled through `phy_trigger_machine()` and runs in `phy_state_machine()`. Under `phydev->lock`, `_phy_state_machine()` handles current state: `PHY_UP` starts autonegotiation, `PHY_NOLINK` and `PHY_RUNNING` poll status and stats, `PHY_CABLETEST` polls cable-test completion, and `PHY_HALTED`/`PHY_ERROR` force link down and request suspend. After unlocking, `_phy_state_machine_post_work()` performs suspend work that must not run under the PHY lock.

Link status changes flow through `phy_check_link_status()`. It calls `phy_read_status()`, moves to `PHY_RUNNING` or `PHY_NOLINK`, updates EEE active state, invokes `phy_link_up()` or `phy_link_down()`, and updates LED triggers. Link down increments `link_down_events` with `WRITE_ONCE()`.

User-facing configuration paths validate first, then lock and delegate. `phy_ethtool_ksettings_set()` validates autoneg, speed, duplex, and advertising masks before updating `phydev` and either triggering the state machine or calling `_phy_start_aneg()`. `phy_mii_ioctl()` supports MII register reads/writes and hardware timestamp setup, but directly mutates state for BMCR and advertisement writes.

Interrupt setup requests a threaded shared IRQ and configures PHY-side interrupts through driver callbacks. During system sleep, the IRQ handler can defer handling by setting `irq_rerun`, disabling the IRQ, and arranging wake events.

Cable tests transition the PHY into `PHY_CABLETEST`, mark carrier down, allocate ethtool notifications, and rely on the state machine to poll completion and restore normal autonegotiation.

## Dependencies
- Kernel networking, ethtool netlink, MDIO/MII, interrupt, workqueue, suspend, SFP, and timestamping interfaces.
- Local `phylib-internal.h` for `phy_speed_down_core()` and downshift helpers.
- Local `phy-caps.h` for supported speed and speed/duplex validation.
- Generic helpers from `phy_device.c` and Clause 45 helpers from neighboring phylib files are invoked through `genphy*()` calls.

## Integration Points
- Net drivers call `phy_start()`, `phy_stop()`, `phy_connect*()` wrappers from `phy_device.c`, ethtool wrappers, and ioctl wrappers.
- `phy_device.c` registers this file's ethtool PHY ops and phylib stubs during module init.
- PHY drivers integrate via `struct phy_driver` callbacks, while MAC drivers observe link changes through `phydev->phy_link_change`.
- Ettool cable test, PLCA, EEE, WoL, stats, link settings, and timestamping all enter through this file.

## Risks
- State transitions require `phydev->lock`; paths such as error handling warn if used from unsafe contexts.
- `phy_mii_ioctl()` bypasses normal PHY control layering and can write registers while state-machine expectations differ.
- Asynchronous `phy_speed_down(sync=false)` can interfere with suspend if a PHY interrupt fires after renegotiation.
- Cable-test error cleanup must restore netif testing state and link signaling; failures can leave userspace-visible test state stale.
- IRQ sleep-transition deferral depends on resume code re-enabling and rerunning the IRQ correctly.

## Test/Build Signals
- Build coverage should include interrupt, polling, PM sleep, PLCA, cable-test, EEE, and timestamp-capable configurations.
- Runtime observability includes netdev link messages, PHY state debug logs, ethtool netlink notifications, link-down event counters, and WARNs from error paths.
- Good regression tests cover `phy_start()`/`phy_stop()` transitions, interrupt fallback to polling, ethtool link settings, MII ioctl register writes, cable-test abort/finish, loopback speed changes, EEE set/get, and WoL delegation.
