# Research: sources/linux/drivers/net/ethernet/intel/e1000e/phy.c

## Purpose
`phy.c` implements the e1000e copper PHY support layer: low-level MDIC/Kumeran register access, PHY address/type discovery, copper link setup, autonegotiation, forced speed/duplex, link polling, cable diagnostics, polarity/downshift detection, reset handling, BM/HV wakeup-register access, and selected silicon workarounds. It is the function-pointer implementation used by adapter-specific MAC code to manage the physical link.

## Important APIs and Data Structures
- Core accessors include `e1000e_read_phy_reg_mdic()`, `e1000e_write_phy_reg_mdic()`, M88/IGP/BM/HV wrappers, and Kumeran helpers `e1000e_read_kmrn_reg*()` / `e1000e_write_kmrn_reg*()`.
- Link setup entry points include `e1000e_setup_copper_link()`, `e1000e_copper_link_setup_m88()`, `e1000e_copper_link_setup_igp()`, and `e1000_copper_link_setup_82577()`.
- Status/diagnostic entry points include `e1000e_phy_has_link_generic()`, `e1000e_check_downshift()`, `e1000e_get_phy_info_m88()`, `e1000e_get_phy_info_igp()`, `e1000_get_phy_info_ife()`, `e1000_get_phy_info_82577()`, and cable-length helpers.
- Reset and power APIs include `e1000e_phy_sw_reset()`, `e1000e_phy_hw_reset_generic()`, `e1000e_phy_reset_dsp()`, `e1000_power_up_phy_copper()`, and `e1000_power_down_phy_copper()`.
- The file mutates `struct e1000_hw`, especially `hw->phy`, `hw->mac`, and `hw->fc`; PHY behavior is selected through `hw->phy.ops`.

## Control Flow
The lowest layer programs `E1000_MDIC`, polls `E1000_MDIC_READY`, validates error/offset bits, and optionally retries based on `hw->phy.retry_enabled` and `retry_count`. Wrapper accessors acquire/release the PHY semaphore and translate pages or addresses for M88, IGP, BM, and HV PHY variants.

Copper link setup first performs PHY-family-specific configuration, then `e1000e_setup_copper_link()` either runs `e1000_copper_link_autoneg()` or calls the configured forced-speed function. Autonegotiation masks requested advertisements by `autoneg_mask`, programs `MII_ADVERTISE` / `MII_CTRL1000`, restarts `MII_BMCR`, optionally waits for completion, then later flow control is resolved through `e1000e_config_fc_after_link_up()`.

Forced-speed paths share `e1000e_phy_force_speed_duplex_setup()` to force MAC and PHY speed/duplex, then perform family-specific MDI/MDIX handling, commit/reset where required, and poll link twice when requested. Diagnostic paths first verify link, then read family-specific status registers to populate polarity, MDIX, 1000T receiver status, and cable length fields.

BM/HV register access uses custom page/address selection. BM wakeup page 800 requires enabling wakeup-register access, writing an address opcode, then reading or writing via a data opcode. HV debug registers use address/data ports at PHY address 2 and route page ranges differently from normal MDIC access.

## Dependencies
- Includes `e1000.h` and `<linux/ethtool.h>`.
- Relies on register macros (`er32`, `ew32`, `e1e_flush`), PHY MII constants, e1000 error codes, bitfield helpers, sleeps/delays, and `e_dbg()`.
- Calls hardware-family operations through `hw->phy.ops`, `hw->mac.ops`, and external e1000e link/flow-control helpers.
- Uses register and bit definitions from e1000e headers such as `phy.h`, `regs.h`, and common Linux MII definitions.

## Integration Points
- Adapter-specific initialization code installs these functions into `hw->phy.ops` based on MAC/PHY generation.
- Netdev open, reset, suspend/resume, ethtool link settings, and PHY diagnostics depend on these routines to program the physical link.
- Wake-on-LAN and low-power state code integrate through BM wakeup-register helpers and `e1000e_set_d3_lplu_state()`.
- Link-state maintenance uses `e1000e_phy_has_link_generic()` and PHY info helpers to feed MAC state, flow-control setup, and user-visible diagnostics.

## Risks
- Incorrect semaphore pairing or wrong `locked`/`page_set` use can deadlock or corrupt page selection.
- MDIC retry behavior masks transient bus issues but can also extend reset/link timing; timeouts and sleeps are hardware-sensitive.
- BM/HV page encoding is easy to break because pages, register numbers, and PHY addresses are remapped by family.
- Forced speed/duplex and LPLU/SmartSpeed changes affect interoperability and power management.
- Some helpers intentionally return success when reset is blocked or when optional ops are absent, so callers must understand those semantics.

## Test and Build Signals
- Build coverage comes from compiling `drivers/net/ethernet/intel/e1000e` with e1000e enabled.
- Runtime signals include successful link up/down transitions, PHY ID detection, `ethtool` link mode changes, cable diagnostics, suspend/resume/WOL behavior, and absence of MDIC timeout debug messages.
- Useful fault paths include invalid PHY offsets, unsupported PHY IDs, link polling failures, forced link without partner support, and BM/HV wakeup-register access while gigabit is enabled.
