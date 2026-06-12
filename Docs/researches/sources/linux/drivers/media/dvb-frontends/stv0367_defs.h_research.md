# Research: sources/linux/drivers/media/dvb-frontends/stv0367_defs.h

## Purpose
`stv0367_defs.h` provides the default register initialization tables for the STV0367 driver. It packages generic terrestrial/cable defaults and Digital Devices OFDM/QAM/base defaults into a selector table consumed by `stv0367.c`.

## Important APIs/Data Structures
- `struct st_register` is a register/value pair with 16-bit address and 8-bit value.
- `STV0367_DEFTAB_GENERIC`, `STV0367_DEFTAB_DDB`, and `STV0367_DEFTAB_MAX` index default-table families.
- `STV0367_TAB_TER`, `STV0367_TAB_CAB`, `STV0367_TAB_BASE`, and `STV0367_TAB_MAX` index terrestrial, cable, and shared/base tables inside a family.
- Large static tables include `def0367ter[]`, `def0367cab[]`, `def0367dd_ofdm[]`, `def0367dd_qam[]`, and `def0367dd_base[]`.
- `stv0367_deftabs[STV0367_DEFTAB_MAX][STV0367_TAB_MAX]` maps family/table selectors to the relevant table pointers.

## Control Flow
The header has no active code. `stv0367_write_table()` in `stv0367.c` iterates a selected table until it reaches an entry with address `0x0000`, then writes each register/value pair by I2C. Standalone attach paths select `STV0367_DEFTAB_GENERIC`; DDB attach selects `STV0367_DEFTAB_DDB`.

## Dependencies
- Includes `stv0367_regs.h` for register address macros such as `R367TER_*` and `R367CAB_*`.
- The tables are tightly coupled to the bitfield/register definitions and to the initialization order expected by `stv0367.c`.
- Comments indicate board/tuner assumptions such as STV4100/default XTAL values and Digital Devices card behavior.

## Integration Points
- `stv0367ter_init()`, `stv0367cab_init()`, and `stv0367ddb_init()` load these tables before mode-specific setup.
- DDB mode uses a base table in addition to OFDM and QAM tables; generic mode uses `NULL` for base.
- These tables are the primary bridge between chip vendor/application-note register recipes and the procedural driver code.

## Risks
- Because this header defines large `static const` arrays, every translation unit including it would get a private copy; currently it is intended for `stv0367.c`.
- Table termination relies on an address of `0x0000`; a legitimate write to address zero cannot be represented except as end-of-table.
- Register recipes are opaque and hardware-specific, making accidental edits difficult to validate by inspection.
- Selector indices must stay synchronized with `stv0367.c` assumptions; invalid `state->deftabs` values would index out of bounds.

## Test/Build Signals
- Compile verifies that all `R367*` register macros exist in `stv0367_regs.h`.
- Runtime smoke tests should confirm initialization reaches the expected chip ID and that loading each selected table does not produce I2C errors.
- Hardware regression tests should compare lock behavior for generic and DDB default-table families after any table edit.
- A simple static script can verify each table ends with `{0x0000, 0x00}`.
