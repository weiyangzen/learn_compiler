# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_lp.h

## Purpose

`phy_lp.h` is the public internal header for the b43 LP-PHY support code. It gives the LP-PHY implementation symbolic names for CCK and OFDM PHY registers, Broadcom 2062 and 2063 radio registers, TX power-control modes, LP-PHY runtime/calibration state, TSSI mux modes, and the exported LP-PHY operations table.

The file does not implement behavior directly. Its main role is to keep hardware register addresses and per-PHY state layout consistent for the LP-PHY driver implementation.

## Important APIs and Data Structures

The largest API surface is a set of `#define` constants:

- `B43_LPPHY_B_*` names map LP-PHY CCK register offsets through `B43_PHY_CCK(...)`.
- `B43_LPPHY_*` names map LP-PHY OFDM register offsets through `B43_PHY_OFDM(...)`.
- `B43_LPPHY_TX_PWR_CTL_CMD_MODE`, `_OFF`, `_SW`, and `_HW` describe the bit mask and encoded values for the TX power-control command register.
- `B43_LP_RADIO`, `B43_LP_NORTH`, and `B43_LP_SOUTH` decorate radio register numbers. South-side 2062 registers are distinguished by OR-ing `0x4000` into the radio register number.
- `B2062_N_*` and `B2062_S_*` enumerate Broadcom 2062 north and south radio registers.
- `B2063_*` enumerates Broadcom 2063 radio registers.

`enum b43_lpphy_txpctl_mode` models the driver's logical TX power-control state as unknown, off, software controlled, or hardware controlled. It is distinct from the raw `B43_LPPHY_TX_PWR_CTL_CMD_*` bit encodings used in the hardware register.

`struct b43_phy_lp` is the LP-PHY private state block. It tracks TX power-control mode, per-band transmit isolation and maximum power values, rate and PA calibration arrays, RSSI/TSSI state, target transmit frequency, power index override, receive power offset, RC and board-architecture values, calibration channel, cached IQ-localization coefficients, saved digital filter state, CRS disable flags, divider state, current channel, antenna mode, and active TX tone frequency.

`enum tssi_mux_mode` names the TSSI mux selections: pre-PA, post-PA, and external. The file also forward-declares `struct b43_phy_operations` and exports `b43_phyops_lp` as the LP-PHY operations table.

## Control Flow

There is no executable control flow in this header. Runtime control flow is implied by the declarations:

- LP-PHY code can read or write PHY registers through the symbolic CCK/OFDM constants.
- Radio setup and calibration code can choose 2062 north, 2062 south, or 2063 register constants depending on the detected radio.
- TX power-control routines can translate between `enum b43_lpphy_txpctl_mode` and the raw TX power-control command register mode bits.
- Driver attach/operation dispatch can bind LP-PHY hardware to the externally defined `b43_phyops_lp` operations table.

## Dependencies

This header depends on definitions supplied by surrounding b43 headers or included translation units:

- `B43_PHY_CCK(...)` and `B43_PHY_OFDM(...)` must be defined before these LP-PHY register constants are used.
- Kernel integer and boolean types such as `u8`, `u16`, `s8`, `s16`, and `bool` must be available from Linux type headers included by users of this header.
- `struct b43_phy_operations` is forward-declared here, but the real definition must come from the b43 PHY operations interface.

The file itself has an include guard, `LINUX_B43_PHY_LP_H_`, and carries a GPL-2.0 SPDX tag.

## Integration Points

The central integration point is the LP-PHY implementation that defines `b43_phyops_lp` and consumes `struct b43_phy_lp`. The header exposes that operations table through an `extern` declaration, so the LP-PHY implementation and its users must agree on the same `struct b43_phy_operations` contract.

The register constants integrate with lower-level b43 PHY/radio access helpers. Code using these names should pass the constants to the standard b43 register read/modify/write paths rather than treating them as ordinary memory addresses.

`struct b43_phy_lp` integrates with the broader b43 device/PHY private data model. Its fields are tuned for calibration, channel state, antenna selection, TX tone generation, TSSI accounting, and TX power behavior, so changes to this structure can affect initialization, channel switching, calibration restore, and transmit power management.

## Risks

The main risk is silent hardware misprogramming. Most constants are numeric register offsets with no type safety; an incorrect value can write the wrong PHY or radio register and may only show up as weak signal, failed calibration, regulatory power issues, or device lockups.

North/south 2062 radio addressing is encoded by macros, with south registers carrying the `0x4000` selector bit. Mixing `B2062_N_*` and `B2062_S_*` names, or bypassing the decorators, risks accessing the wrong radio half.

`struct b43_phy_lp` contains several fields marked with FIXME comments for unknown usage, uncertain array size, or unknown initial value. These are maintenance hazards because callers may depend on implicit zero-initialization or historical hardware behavior rather than documented invariants.

The TX power-control mode appears in both raw register-bit form and logical enum form. Incorrect translation between the two can leave hardware power control disabled or in the wrong control mode.

## Test and Build Signals

This header has no standalone unit tests or runnable code. Useful validation signals are compile-time and driver-level:

- Build the b43 driver with `CONFIG_B43_PHY_LP` enabled so that users of `phy_lp.h` and the external `b43_phyops_lp` symbol are compiled together.
- Treat warnings about undefined macros, missing integer types, or incomplete PHY operation declarations as integration failures.
- Hardware or emulator testing should cover LP-PHY attach, radio identification, channel tuning, TX power-control mode changes, RSSI/TSSI calibration paths, antenna selection, and digital filter save/restore behavior because those are the state areas exposed by this header.
