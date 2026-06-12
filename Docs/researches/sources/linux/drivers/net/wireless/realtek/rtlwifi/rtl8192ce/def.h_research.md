# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/def.h

## Purpose
This header defines RTL8192CE/RTL8188CE device constants, chip-version identifiers, RF/power mode enums, descriptor queue selectors, and small hardware-facing structures. It gives the rest of the driver a shared vocabulary for chip revision detection, RF topology, link/power modes, and RX/H2C data formats.

## Important APIs/Data Structures
Important macros include RSSI/link-quality window sizes, prime channel offset values, RX queue ids, chip-version bit masks, chip bonding identifiers, and RF type bits. `enum version_8192c` enumerates 88C/92C, TSMC/UMC, A/B cut, and 1T2R variants. Other enums describe loopback mode, RF operation type, RF power state, power save mode, power policy, PCI interface select, and TX descriptor queue selection.

`struct phy_sts_cck_8192s_t` models CCK PHY status bytes from received packets. `struct h2c_cmd_8192c` stores a firmware host-to-controller command element id, length, and buffer pointer.

## Control Flow
There is no runtime flow in the header. Runtime code uses these values in chip-version decoding, RF-path selection, media mode programming, power-state transitions, rate table selection, RX status parsing, and H2C command construction.

## Dependencies
The file assumes Linux `BIT()` and fixed-width integer types are already available through included rtlwifi headers. Its enums are consumed by `hw.c`, `phy.c`, `rf.c`, `dm.c`, and shared `rtl8192c/phy_common.c`.

## Integration Points
`hw.c` uses `enum version_8192c` and chip masks to decode `REG_SYS_CFG` and `REG_HPON_FSM`, then sets `rtlphy->rf_type`. PHY and RF code uses `RF_OP_BY_SW_3WIRE`, `RF_OP_BY_FW`, and power-state enums. Descriptor queue selectors are shared with transmit descriptor code in `trx.c` through the composite module.

## Risks
Version constants must match hardware strap/register encodings; mistakes would choose the wrong firmware, RF path count, or calibration tables. The `VERSION_NORMA_...` spelling is part of the current API names and should not be casually renamed. Enum values are hardware-facing, so reordering them can change behavior even if compilation succeeds.

## Test/Build Signals
Successful build of `rtl8192ce` confirms all enum and macro names match users. Runtime signals include correct chip version logging, correct RF type selection (`RF_1T1R`, `RF_1T2R`, or `RF_2T2R`), correct firmware choice in `sw.c`, and successful association on different RTL8188CE/RTL8192CE revisions.
