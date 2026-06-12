# Research: sources/linux/drivers/phy/renesas/phy-rzg3e-usb3.c

## Purpose

This driver initializes the Renesas RZ/G3E USB3 PHY through the generic PHY framework. It programs both USB2 test and USB3 test register windows, manages a shared reset line, and handles system sleep reinitialization.

## Important APIs/Data Structures

`struct rz_usb3` stores the MMIO base, reset control, and `skip_reinit` flag used after resume. The PHY operation table `rzg3e_phy_usb3_ops` exposes only `.init`. Initialization is split into `rzg3e_phy_usb2test_phy_init()`, `rzg3e_phy_usb3test_phy_init()`, and `rzg3e_phy_usb3_init_helper()`.

The USB2 test path configures UTMI control, TX pre-emphasis, OTG tuning, SIDDQ release, and port/PHY reset. The USB3 test path selects parameter registers, asserts hard/pipe reset override bits, enables MPLLA SSC, programs lane configuration, waits for SRAM initialization, marks external load done, and releases override control.

## Control Flow

Probe allocates state, maps MMIO, obtains a shared reset already deasserted through `devm_reset_control_get_shared_deasserted()`, enables runtime PM with devm cleanup, creates one PHY, stores driver data, and registers a simple OF PHY provider.

`rzg3e_phy_usb3_init()` runs the full init helper unless `skip_reinit` is set. Suspend performs `pm_runtime_put()`, asserts reset, and clears `skip_reinit`. Resume deasserts reset, resumes runtime PM, re-runs the init helper, then sets `skip_reinit` so the following PHY init call does not duplicate the resume programming.

## Dependencies

The driver depends on generic PHY, OF, platform devices, runtime PM, reset framework, MMIO access, bitfield helpers, delays, and `readl_poll_timeout_atomic()`. It matches `renesas,r9a09g047-usb3-phy`.

## Integration Points

USB controllers consume the PHY via a simple OF phandle. System power management uses `NOIRQ_SYSTEM_SLEEP_PM_OPS`, so this PHY participates in late suspend/resume sequencing where controller traffic should already be quiesced.

## Risks

The initialization sequence is register-order sensitive and uses fixed delays and a 10 ms SRAM poll timeout. A failed resume leaves reset asserted and runtime PM released, so consumers must handle PHY init failure. The `skip_reinit` flag prevents double initialization after resume, but incorrect PM ordering could skip a needed reprogramming if reset state is changed elsewhere. The file uses shared reset control, so coordination with other reset consumers matters.

## Test/Build Signals

Build requires the PHY, reset, runtime PM, OF, and iopoll APIs. Runtime signals include successful deasserted reset acquisition, PHY provider registration, clean `readl_poll_timeout_atomic()` completion on `USB3_TEST_RAMCTRL`, and no resume fallback through `reset_assert`. Hardware validation should exercise cold init, suspend/resume, repeated PHY init after resume, and failure handling when SRAM init done never appears.
