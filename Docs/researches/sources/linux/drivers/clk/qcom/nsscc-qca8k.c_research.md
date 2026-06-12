# Research: sources/linux/drivers/clk/qcom/nsscc-qca8k.c

## Purpose
This driver exposes the Qualcomm NSS clock controller embedded in the QCA8K/QCA8084 switch block. Unlike the usual Qualcomm clock-controller drivers, it binds as an `mdio_driver`, reaches the hardware through clause 22 MDIO transactions, and publishes a large set of MAC, switch-core, AHB, serdes, and GEPHY clocks plus reset lines to the common clock framework.

## Important APIs/data structures
- `struct clk_rcg2`, `struct clk_branch`, `struct clk_regmap_div`: describe the switch-core source clock, per-MAC TX/RX source clocks, dividers, and gate clocks.
- `static struct clk_regmap *nss_cc_qca8k_clocks[]`: master lookup table indexed by the dt-binding clock IDs.
- `static const struct qcom_reset_map nss_cc_qca8k_resets[]`: reset map for MAC datapaths, serdes, PHYs, security, MDIO, and global reset bits, including a multi-bit `GENMASK(4, 0)` reset entry.
- `convert_reg_to_mii_addr()`, `qca8k_mii_read()`, `qca8k_mii_write()`, `qca8k_mii_page_set()`: the MDIO framing helpers that translate a logical register into page/PHY/register tuples and perform the required multi-frame accesses.
- `qca8k_regmap_read()`, `qca8k_regmap_write()`, `qca8k_regmap_update_bits()`: custom regmap bus callbacks used by `devm_regmap_init()`.
- `static const struct regmap_config nss_cc_qca8k_regmap_config`: ties the regmap to the MDIO-backed callbacks and disables regmap’s internal locking because the driver uses `bus->mdio_lock` directly.
- `nss_cc_qca8k_clock_enable_and_reset()`: acquires the reference clock and toggles the optional GPIO reset line before registration.

## Control flow
- File scope is dominated by clock topology declarations for switch core, MAC0-5, serdes, AHB, TLMM, CNOC, MDIO, and system clocks.
- Probe starts in `nss_cc_qca8k_probe()`, which first calls `nss_cc_qca8k_clock_enable_and_reset()` so the switch reference clock is running before the reset GPIO is toggled.
- The probe then creates a regmap over the MDIO bus with `devm_regmap_init()`.
- All regmap accesses add `QCA8K_CLK_REG_BASE`, derive page/PHY/register fields, lock `bus->mdio_lock`, push the page select write, then perform one read or two writes for the 32-bit payload.
- After regmap creation, `qcom_cc_really_probe()` publishes the clocks and reset controller using `nss_cc_qca8k_desc`.
- Module registration uses `mdio_module_driver()`, so the device lifetime follows MDIO enumeration rather than platform-bus probing.

## Dependencies
- Linux MDIO and PHY layers: `<linux/mdio.h>`, `<linux/phy.h>`, `struct mdio_device`, `struct mii_bus`.
- Qualcomm clock framework helpers from `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, and `reset.h`.
- Device tree bindings from `qcom,qca8k-nsscc.h` and `qcom,qca8k-nsscc` reset IDs.
- Optional GPIO reset handling through `<linux/gpio/consumer.h>`.

## Integration points
- Matches `compatible = "qcom,qca8084-nsscc"`.
- Exports clock IDs and reset IDs consumed by switch, serdes, MDIO, and PHY-related downstream drivers.
- Relies on a single unnamed reference clock from firmware and an optional `"reset"` GPIO line.
- Integrates with the generic Qualcomm CC core through `qcom_cc_really_probe()` instead of the simpler `qcom_cc_probe()` because the regmap is not MMIO-based.

## Risks
- The whole controller depends on MDIO framing and page selection being correct; a wrong page or PHY address calculation would corrupt unrelated switch registers.
- `qca8k_regmap_update_bits()` performs a read-modify-write under the MDIO lock but without additional hardware-level arbitration; external firmware touching the same registers could race.
- `qca8k_mii_write()` logs errors but returns `void`, so a failed upper-half write can leave a half-updated 32-bit register while the caller still sees success from the wrapper path.
- The reset helper assumes enabling the reference clock is sufficient to make the GPIO reset effective; board integration errors around that external clock or GPIO polarity would break bring-up.

## Test/build signals
- Build-time signal is the inclusion of `dt-bindings/clock/qcom,qca8k-nsscc.h` and `dt-bindings/reset/qcom,qca8k-nsscc.h`; those enums must stay aligned with the `nss_cc_qca8k_clocks[]` and reset-map indices.
- Runtime registration is through `mdio_module_driver()`, so enumeration depends on the MDIO bus finding a matching child node.
- There are no self-tests in the file; the best validation signals are successful probe, regmap initialization, and downstream consumers being able to request the published clocks and resets.
