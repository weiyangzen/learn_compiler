# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_dynamic_config.h

## Purpose

This header exposes the dynamic-configuration abstraction shared between the SJA1105/SJA1110 runtime table access implementation and the rest of the DSA driver. It declares per-chip dynamic table operation arrays and the management-route entry format used for CPU-originated packet transmission.

## Important APIs/Data Structures

- `SJA1105_SEARCH` is a special negative index accepted by dynamic reads for tables that support key-based search.
- `struct sja1105_dynamic_table_ops` describes one dynamic table: entry packer, command packer, maximum entry count, packed buffer size, base SPI address, and supported access flags.
- `struct sja1105_mgmt_entry` models the management route entry fields used for directed host-injected frames, including timestamp capture flags, destination MAC, destination ports, and valid/acknowledgement fields.
- `sja1105et_dyn_ops`, `sja1105pqrs_dyn_ops`, and `sja1110_dyn_ops` are declared for selection by chip descriptors.

## Control Flow

- Chip descriptors reference one of the exported dynamic operation arrays.
- Runtime callers pass a block index to dynamic read/write helpers; those helpers resolve the correct `struct sja1105_dynamic_table_ops` and then call the declared packers through function pointers.
- Management transmit code fills `struct sja1105_mgmt_entry`, then writes it through the dynamic management-route block and later reads it back to poll hardware acknowledgement.

## Dependencies

- Includes `sja1105.h` for core driver structures, block indexes, and chip-level declarations.
- Includes `<linux/packing.h>` so function prototypes can use `enum packing_op`.
- Forward-declares `struct sja1105_dyn_cmd`, whose concrete definition is private to the C implementation.

## Integration Points

- `sja1105_dynamic_config.c` defines the operation arrays and implements the packers and dynamic read/write logic.
- `sja1105_spi.c` assigns these arrays to `struct sja1105_info::dyn_ops` for each supported chip family.
- `sja1105_main.c` uses `struct sja1105_mgmt_entry` for management-route transmission and includes the broader dynamic config API through `sja1105.h`.

## Risks

- `struct sja1105_dynamic_table_ops` stores raw function pointers and sizes; a mismatched packer, `packed_size`, or address in the implementation can corrupt hardware state.
- `SJA1105_SEARCH` is meaningful only for tables whose operation flags support search, so callers must not assume negative index reads are generally valid.
- The management-entry layout is intentionally abstracted across chip families; fields such as `enfport` are interpreted as acknowledgement/valid bits by callers.

## Test/Build Signals

- Build signal: chip descriptors compile only if all three exported dyn-op arrays are defined and visible.
- Runtime signal: successful FDB search operations on P/Q/R/S/SJA1110 and successful management-route transmit confirm that the header-level contracts match the implementation.
- API signal: no direct users should need the private `struct sja1105_dyn_cmd`; keeping it opaque confirms callers are using `sja1105_dynamic_config_read/write()` rather than constructing hardware commands themselves.
