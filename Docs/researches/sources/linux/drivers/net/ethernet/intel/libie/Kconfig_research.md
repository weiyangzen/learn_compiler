# Research: sources/linux/drivers/net/ethernet/intel/libie/Kconfig

## Purpose
`libie/Kconfig` declares Intel Ethernet common library components built on top of libeth: the base vendor-specific helper library, admin queue helper library, and firmware logging support library.

## Important APIs/Data Structures
- `config LIBIE`: `tristate`, selects `LIBETH`, provides Intel-specific routines shared by drivers.
- `config LIBIE_ADMINQ`: `tristate`, provides administration queue command interface helpers.
- `config LIBIE_FWLOG`: `tristate`, selects `LIBIE_ADMINQ`, supports firmware logging via admin queue and debugfs.

## Control Flow
Kconfig selection determines which libie module objects are built. `LIBIE` pulls in base libeth; `LIBIE_FWLOG` pulls in admin queue helpers because firmware logging sends admin queue commands.

## Dependencies
- Depends on Kconfig infrastructure and symbols from `libeth/Kconfig`.
- Firmware logging depends on admin queue command definitions and debugfs support at source level.

## Integration Points
- Paired with `libie/Makefile`, which maps these symbols to `libie.o`, `libie_adminq.o`, and `libie_fwlog.o`.
- Intel Ethernet drivers can select the needed libraries rather than duplicating packet-type, admin queue, or firmware log helpers.

## Risks
- `LIBIE` is not user-prompted in this file; it must be selected by drivers or higher-level config.
- Selecting firmware logging without admin queue support would fail, so the explicit `select LIBIE_ADMINQ` is required.

## Test/Build Signals
- Kconfig resolution should automatically select `LIBETH` for `LIBIE` and `LIBIE_ADMINQ` for `LIBIE_FWLOG`.
- Build outputs should match the selected module objects in `libie/Makefile`.
