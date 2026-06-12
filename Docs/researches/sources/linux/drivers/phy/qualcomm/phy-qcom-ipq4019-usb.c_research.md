# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-ipq4019-usb.c

## Purpose
This file implements Qualcomm IPQ4019 USB high-speed and super-speed PHY reset sequencing. It exposes two operation sets selected by compatible string and uses reset controls to power the PHY on and off.

## Important APIs/Data Structures
- `struct ipq4019_usb_phy` stores device, generic PHY, mapped base, POR reset, and optional SRIF reset.
- `ipq4019_usb_hs_phy_ops` and `ipq4019_usb_ss_phy_ops` provide separate `.power_on`/`.power_off` callbacks.
- OF match data directly points to the appropriate `struct phy_ops`.

## Control Flow
Probe maps the register resource, obtains the required `por_rst` and optional `srif_rst`, creates a PHY with ops from match data, stores driver data, and registers a simple provider. SS power-on first asserts POR through power-off, then deasserts POR. HS power-on asserts POR and SRIF, then deasserts SRIF, waits, and deasserts POR. Power-off paths assert the corresponding reset lines with 10 ms waits.

## Dependencies
The driver depends on generic PHY, reset controls, platform MMIO mapping, delay helpers, and OF matching for `qcom,usb-hs-ipq4019-phy` and `qcom,usb-ss-ipq4019-phy`.

## Integration Points
USB controller nodes consume the correct PHY instance through device-tree phandles. The compatible string determines whether SRIF reset is required for the high-speed sequence or ignored for super-speed.

## Risks
The mapped base is not used after probe, so register resource presence is validated but no MMIO programming occurs. Reset names must match firmware exactly. The ops structs do not set `.owner`, unlike many other PHY drivers in this subset.

## Test/Build Signals
Runtime signals include successful reset acquisition and visible reset deassert/assert ordering during PHY power transitions. Build selection is through `CONFIG_PHY_QCOM_IPQ4019_USB`.
