# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x.h

## Purpose
This header is the LAN969x private interface for the Sparx5 driver. It imports common Sparx5 definitions, declares LAN969x-provided symbols, and defines inline port capability classifiers for 2.5G, 5G, 10G, 25G, and RGMII ports.

## Important APIs/Data Structures
- Extern declarations cover `lan969x_desc`, generated VCAP metadata, VCAP instance config, generated register layout arrays, DSM calendar calculation, RGMII configuration, and LAN969x FDMA hooks.
- `lan969x_port_is_2g5()`, `lan969x_port_is_5g()`, `lan969x_port_is_10g()`, `lan969x_port_is_25g()`, and `lan969x_port_is_rgmii()` encode logical port capability maps.
- Included common headers provide `struct sparx5`, `struct sparx5_port`, `struct sparx5_port_config`, register identifiers, and VCAP instance structures.

## Control Flow
There is no runtime control flow beyond inline predicates. The header ties separate LAN969x compilation units together so `lan969x.c` can populate common Sparx5 operation tables and constants with symbols defined in generated and chip-specific files.

## Dependencies
- `../sparx5/sparx5_main.h`, `../sparx5/sparx5_regs.h`, and `../sparx5/sparx5_vcap_impl.h`.
- LAN969x C files listed by the Makefile must define all extern symbols.
- Kernel networking types such as `struct napi_struct`, `struct sk_buff`, and `struct net_device` are supplied transitively by common headers.

## Integration Points
- `lan969x.c` consumes the inline predicates and externs to build `lan969x_ops`, `lan969x_consts`, and `lan969x_desc`.
- LAN969x calendar, RGMII, FDMA, register, and VCAP files include this header for shared declarations.
- Common Sparx5 code reaches LAN969x behavior through function pointers whose prototypes are declared here.

## Risks
- Hard-coded port-number predicates must stay synchronized with hardware target maps and device-tree expectations.
- `lan969x_port_is_25g()` always returns false; any future 25G-capable variant would need an explicit update.
- The include path uses relative `../sparx5/...` names, so directory movement would require coordinated updates.

## Test/Build Signals
- Compiler/linker coverage is the main signal: every extern in the header must resolve when `CONFIG_LAN969X_SWITCH` is enabled.
- Port capability tests should verify that ports 28 and 29 are treated as RGMII and that 2.5G/5G/10G sets match hardware documentation.
- Warnings around missing prototypes or mismatched signatures point to header/API drift between LAN969x units.
