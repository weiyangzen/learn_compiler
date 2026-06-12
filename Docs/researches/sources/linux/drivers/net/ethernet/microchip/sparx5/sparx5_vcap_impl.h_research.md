# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.h

## Purpose

This header defines the Sparx5 VCAP instance contract, chain ID ranges, port key-selection enums, TPID selection enum, and public helper prototypes used by Sparx5 VCAP clients and debug code. It is the local interface for the implementation in `sparx5_vcap_impl.c`.

## Important APIs/data structures

- `struct sparx5_vcap_inst` describes one VCAP instance: type, instance number, lookup counts, chain ID bounds, address counts, Super VCAP mapping data, block allocation, and ingress/egress direction.
- `extern const struct sparx5_vcap_inst sparx5_vcap_inst_cfg[]` exposes the instance configuration table.
- Chain ID macros map Sparx5 lookup stages to common `VCAP_CID_*` ranges for IS0, IS2, ES0, and ES2.
- Port-selection enums describe register encodings for IS0, IS2, ES0, and ES2 keyset generation.
- `enum SPX5_TPID_SEL` describes ES0 TPID match/selection values.
- Public helpers are `sparx5_vcap_get_port_keyset()`, `sparx5_vcap_set_port_keyset()`, and `sparx5_vcap_is_known_etype()`.

## Control flow

The header itself has no runtime flow. It shapes implementation dispatch by defining the enum values that `sparx5_vcap_impl.c` writes to and reads from hardware selector registers. Chain ID macros are used by helper functions to convert common VCAP chain IDs into Sparx5 lookup indexes.

## Dependencies

- Includes `linux/types.h`, `linux/list.h`, `vcap_api.h`, and `vcap_api_client.h`.
- Depends on common VCAP chain ID constants and keyfield-set enums.
- The enum numeric values must match Sparx5 hardware register encodings used by `sparx5_main_regs.h` field macros.

## Integration points

- Included by `sparx5_vcap_impl.c` for definitions and exported helper prototypes.
- Included by `sparx5_vcap_debugfs.c` so debug output can decode the same selector values used by the implementation.
- Used by other Sparx5 VCAP/TC code that needs to query or alter per-port keyset selection before adding rules.
- Chain IDs form the interface between common TC/VCAP rule chains and physical Sparx5 lookup stages.

## Risks

- The enum values are hardware ABI. Reordering or renumbering any selector can silently program wrong keyset modes.
- Several enums share similarly named values across IS0/IS2/ES2 but target different registers; mixing them would produce invalid selectors.
- Chain range macros depend on common VCAP chain size constants. Any upstream change to `VCAP_CID_LOOKUP_SIZE` or stage IDs must be checked against Sparx5 lookup conversion helpers.
- `enum SPX5_TPID_SEL` is uppercase unlike the other enum type names; style-only changes could break existing references.

## Test/build signals

- Compile coverage comes from all Sparx5 VCAP implementation and debugfs code including this header.
- Runtime signals include correct lookup conversion for each chain range and correct debugfs decoding of selector values.
- TC rules using different protocols should cause `sparx5_vcap_get_port_keyset()` and `sparx5_vcap_set_port_keyset()` to operate on the intended lookup stage.
