# Research: sources/linux/arch/mips/alchemy/devboards/db1xxx.c

## Purpose
This file is the top-level Alchemy DB/PB1xxx board dispatcher. It centralizes board-type naming, selects the correct board setup routine based on CPU type, and schedules later PCI and device registration hooks based on CPLD board identity.

## Important APIs/Data Structures
- `board_type_str()` maps `BCSR_WHOAMI` board IDs to human-readable names.
- `get_system_type()` exposes that string to generic platform code.
- `board_setup()` selects `db1000_board_setup()`, `db1200_board_setup()`, `db1300_board_setup()`, or `db1550_board_setup()`.
- `db1xxx_arch_init()` and `db1xxx_dev_init()` are registered via `arch_initcall` and `device_initcall`.

## Control Flow
Early boot reaches `board_setup()` from the common Alchemy setup code, which switches on `alchemy_get_cputype()` and panics if board support cannot initialize. Later, `db1xxx_arch_init()` checks the board ID and registers a PCI host where required for DB1500/PB1500 or DB1550/PB1550. `db1xxx_dev_init()` then sets the machine name and calls the board-specific device-registration routine matching the detected board family.

## Dependencies
- CPU type helpers from Alchemy core.
- BCSR board-identification reads from `bcsr_read(BCSR_WHOAMI)`.
- Per-board setup/device hooks implemented in `db1000.c`, `db1200.c`, `db1300.c`, and `db1550.c`.

## Integration Points
This file is the glue that turns generic Alchemy boot into a concrete board personality. Generic code calls `get_system_type()` and `board_setup()`, while Kbuild and initcall ordering ensure later board-specific PCI and platform-device registration occurs automatically.

## Risks
- A missing or incorrect `BCSR_WHOAMI` decode can route initialization into the wrong board family.
- `board_setup()` panics on failure, so probe mistakes are fatal rather than recoverable.
- Device registration is split across CPU-type and board-ID decisions; inconsistencies between the two would be hard to diagnose.

## Test/Build Signals
- Boot logs should show the expected board name from `get_system_type()`.
- Successful initcall execution is indirectly validated by platform devices and PCI hosts appearing only on the intended boards.
