# Research: sources/linux/drivers/net/ethernet/sfc/falcon/falcon_boards.c

## Purpose

`falcon_boards.c` maps Falcon board revision information to board-specific initialization, sensor monitoring, power control, PHY LED setup, and cleanup. It supports SFE4001, SFE4002, SFE4003, and SFN4112F boards and exposes a single probe entry, `falcon_probe_board()`, used after NVRAM has identified the board revision.

## Important APIs and Data Structures

- `FALCON_BOARD_TYPE()`, `FALCON_BOARD_MAJOR()`, and `FALCON_BOARD_MINOR()` unpack the host-order revision word.
- `board_types[]` maps board IDs to `struct falcon_board_type` callbacks: `init`, `init_phy`, `fini`, `set_id_led`, and `monitor`.
- LM87 helpers include `ef4_init_lm87()`, `ef4_fini_lm87()`, `ef4_check_lm87()`, and per-board register tables such as `sfe4002_lm87_regs`, `sfn4112f_lm87_regs`, and `sfe4003_lm87_regs`.
- SFE4001 uses a PCA9539 I/O expander and MAX6647-compatible temperature monitor, tracked through `falcon_board(efx)->ioexp_client` and `hwmon_client`.
- SFE4001 exposes a `phy_flash_cfg` sysfs device attribute to enter or leave PHY flash configuration mode by toggling `PHY_MODE_SPECIAL`.
- LED callbacks use PHY-specific helpers such as `falcon_qt202x_set_led()`, `tenxpress_set_id_led()`, and TXC GPIO helpers.

## Control Flow

`falcon_probe_board()` stores the board major/minor revision and scans `board_types[]` for a matching board type ID. On success, later NIC probe code calls the selected `init()` callback.

LM87-backed boards initialize by creating an I2C hwmon client, clearing alarm state, writing board-specific voltage/temperature limits, then writing common board and Falcon junction critical limits. Monitoring reads alarm registers, masks board-specific false or unused sensors, checks critical temperatures, distinguishes electrical faults from non-critical thermal problems, logs any alarm, and returns `-ERANGE` for hardware failure.

SFE4001 initialization creates a MAX6647 or dummy hwmon client, raises the high temperature limit, creates a PCA9539 dummy client, optionally stops MAC stats if `PHY_MODE_SPECIAL` is active, powers the PHY, then creates the `phy_flash_cfg` sysfs attribute. Cleanup removes the attribute, powers the board off, and unregisters I2C clients.

SFE4001 power-on first clears temperature alerts, enables expander outputs, power-cycles rails if needed, then attempts up to 20 DSP boot cycles. Each attempt enables the 1.2 V, 2.5 V, 3.3 V, and 5 V rails, then 1.0 V, and waits for the DSP to assert AFE power. In special flash mode it avoids normal DSP/AFE expectations and simply waits one second.

SFE4002, SFN4112F, and SFE4003 have simpler LM87 init paths plus PHY LED setup. SFE4003 gates GPIO LED access on board revision because early boards did not wire LEDs to GPIOs.

## Dependencies

This file depends on Linux I2C and rtnetlink APIs plus driver-local `net_driver.h`, `phy.h`, `efx.h`, `nic.h`, and `workarounds.h`. It depends on callbacks and data from `falcon.c` for stats control, port reconfiguration, and board storage via `falcon_board(efx)`. It also depends on PHY helper APIs for TenXpress, QT202x, and TXC43128 LED/GPIO programming.

## Integration Points

- `falcon_probe_board()` is called during Falcon NVRAM probe after the board revision word is read.
- Board `init()` and `fini()` are called by Falcon NIC probe/remove.
- Board `monitor()` is called from `falcon_monitor()` and can force PHY shutdown or low-power behavior through its return code.
- Board `init_phy()` is called by PHY or port setup code to apply board-specific LED wiring.
- Board `set_id_led()` is exposed through Falcon NIC type `set_id_led` and ultimately ethtool LED identification.
- `phy_flash_cfg_store()` takes the rtnl lock, checks driver readiness and netdev running state, toggles `PHY_MODE_SPECIAL`, re-powers SFE4001, reconfigures the port, and stops/starts stats around the mode where the MAC stats clock is unavailable.

## Risks

- SFE4001 power sequencing is delay-sensitive and controlled by active-low expander bits. Incorrect bit polarity or timing can leave the PHY unpowered or partially powered.
- Several sensor alarms are read-to-clear. Monitoring the wrong register can unintentionally clear faults or trigger undesired power changes.
- `phy_flash_cfg` changes are only safe while the device is ready and closed; bypassing that guard would race active networking and stats DMA.
- `CONFIG_SENSORS_LM87` and `CONFIG_SENSORS_LM90` alter whether real hwmon clients or dummy/no-op paths are used. Build variants need coverage because behavior changes silently under `#if`.
- Early board revisions have known sensor and LED wiring quirks. Removing revision masks can cause false over-temperature failures or invalid GPIO operations.
- Board monitor failures are escalated by `falcon_monitor()` into PHY low-power reconfiguration, so transient I2C errors can have visible link impact.

## Test and Build Signals

- Compile with LM87 and LM90 sensor configs enabled and disabled to cover both real and stub helper paths.
- Probe tests should cover known board IDs and verify unknown IDs return `-ENODEV` with an error log.
- SFE4001 hardware tests should validate power-on success, timeout cleanup, `phy_flash_cfg` toggling, stats stop/start behavior, and cleanup unregistering both I2C clients.
- LM87 board tests should validate alarm masking for SFE4002 A0, SFE4003 A0-A2, and SFN4112F unused sensors.
- LED tests should exercise `set_id_led()` and `init_phy()` callbacks for each board, especially SFE4003 pre-A3 no-op behavior.
