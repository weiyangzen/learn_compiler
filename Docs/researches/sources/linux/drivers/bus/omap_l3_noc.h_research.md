# Research: sources/linux/drivers/bus/omap_l3_noc.h

## Purpose

This header is the static data and register-definition companion for the OMAP L3 NoC error handler. It defines the wire-format constants used by the `.c` file and embeds the SoC-specific target lists, master lists, flagmux layouts, and prebuilt `struct omap_l3` descriptors for supported OMAP4/5, DRA7, and AM4372 families.

## Important APIs/Data Structures

- Register and bitfield constants such as `L3_TARG_STDERRLOG_*`, `L3_FLAGMUX_*`, `CLEAR_STDERR_LOG`, `CUSTOM_ERROR`, and the `l3_transaction_type[]` string table define how the runtime driver decodes interrupt status and target logs.
- `struct l3_masters_data`, `struct l3_target_data`, `struct l3_flagmux_data`, and `struct omap_l3` are the core metadata types consumed by `omap_l3_noc.c`.
- Static arrays such as `omap_l3_target_data_clk1`, `omap_l3_target_data_clk2`, `dra_l3_target_data_clk1`, and `am4372_l3_target_data_200f` define target index to offset/name mappings.
- Static master tables such as `omap_l3_masters`, `dra_l3_masters`, and `am4372_l3_masters` resolve initiator IDs to human-readable names.
- `omap4_l3_data`, `omap5_l3_data`, `dra_l3_data`, and `am4372_l3_data` are ready-made `struct omap_l3` templates that the driver copies at probe time.

## Control Flow

- There is no executable control flow in this header, but it directly drives runtime behavior.
- Probe in `omap_l3_noc.c` selects one of the exported static `struct omap_l3` templates via the OF match table.
- IRQ handling later indexes into the target arrays by flagmux bit position, looks up the target register offset and name, and then resolves master IDs through the companion master arrays.
- Resume logic also writes back flagmux masks using the offsets defined here.

## Dependencies

- The header assumes kernel base types and helpers such as `u32`, `u8`, `ARRAY_SIZE`, and `BIT`.
- It is tightly coupled to `omap_l3_noc.c`, which interprets all constants and consumes every static descriptor.

## Integration Points

- OF match data in the `.c` file points directly at the `struct omap_l3` templates defined here.
- All printed diagnostics in the runtime handler depend on these name tables to turn target bits and master IDs into readable labels.
- The `mst_addr_mask` values here are critical for decoding hardware master IDs correctly on each SoC family.

## Risks

- Because the SoC description is encoded as static C data, stale offsets or wrong target ordering will silently produce misleading diagnostics rather than obvious probe failures.
- Some entries intentionally use `L3_TARGET_NOT_SUPPORTED`; mishandling those in the runtime driver would turn reserved bits into spurious faults.
- The data is large and repetitive, so copy/paste mistakes between SoC tables are a realistic maintenance hazard.

## Test/Build Signals

- Build signal: successful compilation of `omap_l3_noc.c` proves these definitions satisfy the runtime driver’s structure and symbol requirements.
- Runtime signal: correct master and target names in logged L3 errors are the practical validation that offsets, bit positions, and masks in this header match hardware.
- Regression signal: misdecoded or unnamed fault reports usually indicate stale table data here rather than generic IRQ framework problems.
