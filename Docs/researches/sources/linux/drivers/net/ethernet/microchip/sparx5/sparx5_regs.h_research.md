# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_regs.h

## Purpose
Declares generated Sparx5 register metadata enums and extern arrays. It is the index contract for the platform-specific tables defined in `sparx5_regs.c`.

## Important APIs/Data Structures
The header defines enum families for target sizes (`sparx5_tsize_enum`), register addresses (`sparx5_raddr_enum`), register counts (`sparx5_rcnt_enum`), group addresses (`sparx5_gaddr_enum`), group counts (`sparx5_gcnt_enum`), group sizes (`sparx5_gsize_enum`), field positions (`sparx5_fpos_enum`), and field sizes (`sparx5_fsize_enum`). It declares extern arrays with matching `_LAST` lengths.

## Control Flow
No runtime control flow is present. The header provides symbolic indexes so generated register access layers can resolve device-specific layout values.

## Dependencies
This header has no include dependency beyond standard C enum support. It must remain synchronized with `sparx5_regs.c` and generated register macro headers used throughout the Sparx5 driver.

## Integration Points
All hardware-facing source files indirectly rely on these definitions through register accessor macros and platform data. Relevant groups include ANA, ASM, DSM, HSCH, PTP, QFWD, QSYS, REW, XQS, and device/PCS targets.

## Risks
Enum order is ABI-like within the driver: changing it without regenerating the tables corrupts every indexed lookup. Missing enum values for a macro used elsewhere would cause build failures; wrong values can build but program incorrect hardware addresses.

## Test/Build Signals
Build confirms enum names match array initializers and register macro usage. Runtime validation is device probe plus exercising major blocks such as port bring-up, TC offload, PTP, and QoS without register access errors.
