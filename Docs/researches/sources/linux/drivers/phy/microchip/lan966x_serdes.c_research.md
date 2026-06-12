# Research: sources/linux/drivers/phy/microchip/lan966x_serdes.c

## Purpose
`lan966x_serdes.c` implements the Microchip LAN966X SerDes generic PHY provider. It exposes PHYs for copper, 6G SerDes, and RGMII macros, maps a requested Ethernet port and interface mode to hardware mux bits, and configures SGMII/QSGMII lane state or RGMII delay/clock state.

## Important APIs and Data Structures
- `struct serdes_mux` describes valid combinations of macro index, port, generic PHY mode, Ethernet submode, hardware configuration mask, and mux value.
- `lan966x_serdes_muxes[]` is the static routing table for QSGMII, GMII, SGMII, and RGMII variants.
- `struct serdes_ctrl` stores mapped HSIO registers, device pointer, all created PHYs, and the detected 125 MHz reference-clock flag.
- `struct serdes_macro` stores per-PHY macro index, selected port, parent controller, current speed, and mode.
- `struct lan966x_sd6g40_*` structures convert SGMII/QSGMII setup arguments into concrete lane register values.
- Generic PHY operations are `serdes_set_mode()` and `serdes_set_speed()`.
- OF translation is handled by `serdes_simple_xlate()`, which expects two phandle cells: port and SerDes index.

## Control Flow
- Probe maps the main HSIO register resource and a second hardware-status resource, creates one generic PHY for every `SERDES_MAX` macro index, reads PLL configuration to determine whether the reference is 125 MHz, stores driver data, and registers the OF provider.
- During xlate, the provider validates two arguments, finds the PHY with the requested macro index, stores the requested port into its `serdes_macro`, and returns that PHY.
- `serdes_set_mode()` validates `PHY_MODE_ETHERNET`, normalizes 1000BASE-X/2500BASE-X to SGMII handling, normalizes QUSGMII to QSGMII, sets speed defaults, then searches `lan966x_serdes_muxes[]` for an exact `(idx, port, mode, submode)` match.
- On a match, it updates `HSIO_HW_CFG`, records the active mode, and dispatches by macro class: copper returns immediately, 6G SerDes calls `lan966x_sd6g40_setup()`, and RGMII calls `lan966x_rgmii_setup()`.
- `lan966x_sd6g40_setup()` selects QSGMII or SGMII lane mode and uses detected reference clock plus speed to choose MPLL multiplier, ref divider, TX/RX rate, loopback, polarity, and reset/data-enable bits. It checks MPLL, TX common-mode, RX PLL, and TX state before enabling data.
- `serdes_set_speed()` only reprograms RGMII state, since RGMII TX clock configuration depends on link speed.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, Ethernet PHY mode definitions, platform device, OF, MMIO, and module support.
- The file includes `dt-bindings/phy/phy-lan966x-serdes.h` for macro index helpers such as `SERDES6G()`, `CU()`, `RGMII()`, and bounds such as `SERDES_MAX`.
- Register definitions and bitfield helpers come from `lan966x_serdes_regs.h`.

## Integration Points
- Ethernet/switch clients use a two-cell PHY specifier containing port and macro index.
- The driver consumes hardware PLL status to choose between 125 MHz and non-125 MHz reference configurations.
- RGMII clients can call `.set_speed` to update TX clock and delay setup after link speed changes.
- `PHY_INTERFACE_MODE_1000BASEX` and `PHY_INTERFACE_MODE_2500BASEX` are mapped to the SGMII programming path with speed differences.

## Risks
- The mux table is the authority for valid port/macro/mode combinations. Missing or wrong entries return `-EINVAL` or route a port incorrectly.
- `serdes_set_mode()` ORs the current `HSIO_HW_CFG` value with mux bits before masked update, which preserves previous unmasked state. This is intentional-looking but makes stale state interactions important to test.
- 6G setup uses fixed sleeps and single status reads rather than polling loops; marginal hardware timing can surface as `-EIO`.
- RGMII delay logic maps interface names to TX/RX DLL enables in a compact way, so mode interpretation errors can shift clock delay to the wrong side.
- Speed defaults to 1000 except for 2500BASE-X unless set later, which matters for RGMII clock programming.

## Test and Build Signals
- Built when `CONFIG_PHY_LAN966X_SERDES` selects `lan966x_serdes.o`.
- Compile coverage needs generic PHY, OF, MMIO, Ethernet PHY mode definitions, and the LAN966X dt-bindings/header pair.
- Probe tests should cover both MMIO resources, PHY creation for all macro indexes, and PLL reference detection.
- Runtime tests should cover table matches and failures for QSGMII, SGMII, GMII, RGMII variants, 1000BASE-X/2500BASE-X normalization, QUSGMII normalization, and RGMII `.set_speed`.
- Hardware validation should inspect MPLL/TX/RX status errors from `lan966x_sd6g40_reg_cfg()` and link operation on every supported mux entry.
