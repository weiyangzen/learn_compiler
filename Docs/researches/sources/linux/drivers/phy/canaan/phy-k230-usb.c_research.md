# Research: sources/linux/drivers/phy/canaan/phy-k230-usb.c

## Purpose

This file implements the Canaan Kendryte K230 USB 2.0 PHY driver. It exposes two generic PHY instances backed by the K230 HiSysConfig system-controller register area and applies fixed analog/control tuning plus per-port pull-up/pull-down policy during PHY power transitions.

## Important APIs and Data Structures

- `struct k230_usb_phy_global` stores the shared MMIO base and the two per-port instances.
- `struct k230_usb_phy_instance` stores a pointer back to global state, the generic PHY handle, test/control register offsets, and the port index.
- `K230_PHY_CTL0_VAL` and `K230_PHY_CTL1_VAL` are fixed register images built with `FIELD_PREP()` over many USB PHY tuning bitfields.
- `k230_usb_phy_ops` provides `.power_on` and `.power_off`.
- `k230_usb_phy_xlate()` implements custom OF PHY lookup using phandle argument 0 as the PHY index.

## Control Flow

`k230_usb_phy_probe()` allocates global state, maps resource 0, initializes static register offsets for USB0 and USB1, creates two generic PHYs, stores instance data with `phy_set_drvdata()`, and registers an OF PHY provider.

`k230_usb_phy_power_on()` writes the fixed CTL0 and CTL1 tuning values to the selected PHY's control block. It then reads `TEST_CTL3`, enables `USB_IDPULLUP0`, and configures data-line pull-downs depending on index: PHY 1 enables `USB_DMPULLDOWN0` and `USB_DPPULLDOWN0`, while PHY 0 clears them.

`k230_usb_phy_power_off()` clears the DM/DP pull-down bits for the selected instance. It does not undo the full CTL0/CTL1 programming or clear the ID pull-up bit.

## Dependencies

The driver depends on platform device probing, device-managed MMIO mapping, generic PHY APIs, OF address/PHY provider support, and bitfield helpers. It matches `canaan,k230-usb-phy`.

The Kconfig entry requires OF and selects `GENERIC_PHY`, and the Makefile builds this file when `CONFIG_PHY_CANAAN_USB` is enabled.

## Integration Points

USB controller nodes can reference this provider with an index argument from 0 to 1. `k230_usb_phy_xlate()` validates that index against `MAX_PHYS` and returns the corresponding `struct phy`.

The driver assumes both PHYs live under the same mapped HiSysConfig register resource. Register offsets are local constants rather than read from child nodes.

## Risks

The provider assumes `args->args[0]` exists, but it does not check `args_count`; malformed device tree data could read an absent argument. Register programming is fixed and not parameterized by device tree, so board-specific tuning changes require source changes.

Power-off only clears data pull-downs and leaves other power-on changes intact. This may be intentional for the K230 block, but it means power state is not a full register restore.

## Test and Build Signals

Build signal: `CONFIG_PHY_CANAAN_USB=y/m` compiles this file through `phy-k230-usb.o`.

Runtime signals include successful mapping of resource 0, two successful `devm_phy_create()` calls, successful OF provider registration, and USB controller consumers obtaining PHY index 0 or 1. Hardware smoke tests should verify USB0 and USB1 connect/disconnect behavior and confirm the index-specific pull-down policy matches board wiring.
