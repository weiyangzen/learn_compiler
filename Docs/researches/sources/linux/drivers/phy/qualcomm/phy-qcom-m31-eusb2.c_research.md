# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-m31-eusb2.c

## Purpose

This driver exposes the Qualcomm M31 eUSB2 high-speed PHY as a generic PHY provider. It programs a fixed eUSB2 register bring-up sequence, coordinates a downstream repeater PHY, and manages the local reference clock, reset, and `vdd`/`vdda12` regulator supplies for the `qcom,sm8750-m31-eusb2-phy` compatible.

## Important APIs/Data Structures

- `struct m31_phy_tbl_entry` describes masked register writes with offset, mask, and unshifted value.
- `struct m31_eusb2_priv_data` groups the setup, override, reset sequences and the FSEL value used by a compatible.
- `struct m31eusb2_phy` stores the generic PHY, MMIO base, match data, current mode, regulators, clock, reset, and repeater PHY handle.
- `m31eusb2_phy_write_readback()` performs read-modify-write and verifies the masked result.
- `m31eusb2_phy_gen_ops` wires `.init`, `.exit`, and `.set_mode` into the PHY framework.

## Control Flow

- Probe allocates `struct m31eusb2_phy`, gets match data, maps resource 0, obtains an exclusive reset, the unnamed clock, the regulator bulk supplies, creates the PHY, fetches repeater PHY index 0, and registers an `of_phy_simple_xlate` provider.
- `m31eusb2_phy_init()` enables regulators, initializes the repeater, enables the clock, pulses the PHY reset, then applies setup, FSEL, override, and reset sequences.
- `m31eusb2_phy_set_mode()` records the requested mode locally and forwards the same mode/submode to the repeater with `phy_set_mode_ext()`.
- `m31eusb2_phy_exit()` disables the clock, disables regulators, and exits the repeater.

## Dependencies

- Kernel PHY framework, platform driver helpers, reset framework, common clock framework, MMIO accessors, delay helpers, and regulator consumer APIs.
- The repeater is an external PHY referenced from device tree; this driver depends on it being present and mode-compatible.
- Bitfield helpers are used for FSEL placement and masked table writes.

## Integration Points

- Device tree binding is selected by `qcom,sm8750-m31-eusb2-phy`.
- Consumers obtain the provided PHY through OF PHY lookup, while the driver itself obtains a child/linked repeater PHY with `devm_of_phy_get_by_index()`.
- The init tables tune UTMI common override, POR, PLL enable, FSEL selection, suspend, SIDDQ, transmit pre-emphasis/swing/slew, and PLL lock time registers.

## Risks

- `m31eusb2_phy_init()` ignores return values from the three sequence helpers after clock/reset setup; failed register verification will not abort the init path.
- The error path after `clk_prepare_enable()` returns `0` instead of the failing `ret`, which can hide clock-enable failures after regulators and repeater state were partially manipulated.
- The write-readback helper uses `pr_err()` instead of device-scoped logging, reducing context for failures.
- Repeater mode and lifecycle errors directly affect this PHY; missing or incorrectly ordered repeater operations can leave USB2 signaling unusable.

## Test/Build Signals

- Build coverage requires this file to compile as a platform driver using `module_platform_driver(m31eusb2_phy_driver)`.
- Probe success should show the PHY provider registered and all required resources resolved: MMIO resource 0, reset, clock, `vdd`, `vdda12`, and repeater PHY index 0.
- Runtime validation should exercise PHY init/exit and mode forwarding through a USB controller using this PHY.
- Useful failure signals are regulator enable errors, repeater init/mode errors, clock errors, and readback failures from masked register writes.
