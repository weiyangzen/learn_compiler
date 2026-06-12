# Research: sources/linux/drivers/phy/microchip/sparx5_serdes.h

## Purpose
`sparx5_serdes.h` defines shared types and MMIO helper functions for the Sparx5/LAN969X SerDes driver. It describes SerDes limits, supported internal types and modes, SoC match data, per-lane state, private driver state, and register address/read-modify-write helpers.

## Important APIs and Data Structures
- `SPX5_SERDES_MAX` caps the PHY array at 33 entries.
- `enum sparx5_serdes_type` distinguishes 6G, 10G, and 25G macro families.
- `enum sparx5_serdes_mode` enumerates internal modes: none, 2G5, QSGMII, 100FX, 1000BASEX, and SFI.
- `enum sparx5_10g28cmu_mode` names main and auxiliary CMU selections.
- `enum sparx5_target` differentiates Sparx5 and LAN969X match behavior.
- `struct sparx5_serdes_macro` stores one PHY lane's runtime state and selected media.
- `struct sparx5_serdes_match_data` packages SoC type, constants, operations, register iomap, iomap size, and target-size table.
- `sdx5_addr()`, `sdx5_inst_baseaddr()`, `sdx5_rmw()`, `sdx5_inst_rmw()`, `sdx5_rmw_addr()`, `sdx5_inst_get()`, and `sdx5_inst_addr()` provide the register addressing and masked write primitives used by the C file.

## Control Flow
- The header itself contains inline helper control flow for register address calculation and read-modify-write operations.
- Address helpers validate tuple indices with `WARN_ON()` and compute addresses from target base, group base, group instance/width, register address, and register instance/width.
- RMW helpers read the current register value, merge masked bits, and write the result back.
- The C file supplies runtime control by filling `sparx5_serdes_private`, selecting match data, and calling these helpers with register tuple macros from the included register header.

## Dependencies
- The header includes `sparx5_serdes_regs.h` for target IDs, register tuple macros, field definitions, and `NUM_TARGETS`.
- It relies on Linux MMIO primitives and warning macros through the included register definitions and surrounding kernel context.
- Types such as `struct device`, `struct phy`, `phy_interface_t`, and `enum phy_media` are used by structures and are provided by the including C file's kernel headers.

## Integration Points
- `sparx5_serdes.c` uses these definitions for all lane state, SoC match descriptors, CMU lookup/type callbacks, and register access.
- The inline helpers abstract over multi-target register bases so the same driver logic can address Sparx5 and LAN969X iomaps.
- Match data callbacks allow SoC-specific SerDes type assignment and CMU mapping while keeping the public PHY operations shared.

## Risks
- `sdx5_addr()` indexes `base[id + tinst]`; incorrect target IDs or instance counts can access an unmapped register base.
- The helpers only warn on out-of-range tuple indices and still compute an address, so invalid generated register metadata can remain dangerous at runtime.
- The global maximum of 33 PHYs must stay consistent with the largest SoC constants and arrays used by the C file.
- The header guard closing comment names a register header rather than this header, which is cosmetic but may slow manual review.

## Test and Build Signals
- Compile coverage comes through `sparx5_serdes.c`.
- Static validation should ensure target IDs, `NUM_TARGETS`, and `SPX5_SERDES_MAX` match the register maps and match-data constants used by the driver.
- Runtime validation is indirect: all successful SerDes configuration, reset, power, and validation paths depend on these address and RMW helpers computing correct MMIO locations.
