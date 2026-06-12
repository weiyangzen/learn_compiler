# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.h

## Purpose

`vega10_processpptables.h` declares the public interface for Vega10 PowerPlay table processing and defines Vega10 I2C/DDC line IDs used while translating PowerTune table sensor bus metadata.

## Important APIs and Data Structures

The public symbols are `vega10_pptable_funcs`, `vega10_get_number_of_powerplay_table_entries()`, `vega10_get_powerplay_table_entry()`, and `vega10_baco_set_cap()`.

`enum Vega10_I2CLineID` defines firmware-facing line identifiers for DDC1 through DDC6, SCL/SDA, and DDCVGA. The `Vega10_I2C_*` macros define the driver-facing SCL/SDA pin IDs that `vega10_processpptables.c` writes into the runtime TDP table.

The `vega10_get_powerplay_table_entry()` callback signature passes the hwmgr, raw Atom state entry, destination `pp_power_state`, raw root PowerPlay table, and computed classification flags.

## Control Flow

This header has no executable flow. Its declarations support a lifecycle where generic hwmgr code calls `vega10_pptable_funcs.pptable_init`, enumerates entries with `vega10_get_number_of_powerplay_table_entries()`, decodes individual entries through `vega10_get_powerplay_table_entry()`, and releases allocations through the function table's fini hook.

The I2C constants support the parser branch where PowerTune table revisions store a compact line ID rather than explicit SCL/SDA pin numbers.

## Dependencies

The header includes `hwmgr.h`, giving it access to `struct pp_hwmgr`, `struct pp_table_func`, `struct pp_power_state`, and related PowerPlay types.

It is implemented by `vega10_processpptables.c` and consumed by Vega10 hwmgr code that needs PPT lifecycle functions, state enumeration, and BACO capability setup.

## Integration Points

`vega10_pptable_funcs` is the main integration point with the generic table manager. `vega10_get_powerplay_table_entry()` integrates raw firmware state records with hardware-state construction by accepting a caller-provided callback.

The I2C mapping constants integrate `vega10_pptable.h` PowerTune records with the TDP table fields later used by power-tune and thermal code for external sensor metadata.

## Risks

The I2C pin macros are raw numeric constants. If firmware line IDs or driver pin IDs diverge, sensor bus routing in the generated TDP table will be wrong without compiler help.

The callback for `vega10_get_powerplay_table_entry()` uses `void *` for raw table payloads, so type correctness is enforced by convention between caller and implementation.

The header exposes no bounds contract for `entry_index`; callers must rely on `vega10_get_number_of_powerplay_table_entries()` and the implementation's validation.

## Test and Build Signals

Build validation should catch callback signature drift, `struct pp_table_func` layout changes, and missing `hwmgr.h` type declarations.

Runtime signals come from successful PPT init/fini, correct entry counts, correct power-state classification flags, successful callback decoding, and correct SCL/SDA values in TDP tables for all declared Vega10 I2C line IDs.
