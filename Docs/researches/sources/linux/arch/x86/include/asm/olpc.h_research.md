# Research: sources/linux/arch/x86/include/asm/olpc.h

## Purpose
Defines OLPC-specific board-identification helpers, suspend hooks, and GPIO assignments for x86 OLPC platforms.

## Important APIs/Data Structures
- `struct olpc_platform_t`, `OLPC_F_PRESENT`, and `OLPC_F_DCON` hold the basic board presence and feature state.
- `olpc_board()`, `olpc_board_pre()`, `machine_is_olpc()`, `olpc_has_dcon()`, and `olpc_board_at_least()` are the primary board/revision helpers.
- `do_olpc_suspend_lowlevel()`, `olpc_xo1_pm_wakeup_set()`, `olpc_xo1_pm_wakeup_clear()`, and `pci_olpc_init()` are the exported platform hooks.
- The `OLPC_GPIO_*` constants define the platform's fixed GPIO wiring.

## Control Flow
- When `CONFIG_OLPC` is disabled the platform-detection helpers collapse to trivial false-returning stubs.
- The board helpers encode the OLPC convention that major revisions live in bits `0x0ff0` and preproduction boards have a minor value below 8.

## Dependencies
- Depends on `asm/geode.h` because several GPIO lines are expressed through Geode-specific helper macros.

## Integration Points
- Used by OLPC display-controller, power-management, GPIO, and PCI platform code that needs to branch on board revision or DCON presence.

## Risks
- Revision comparisons assume the historical OLPC encoding remains stable. Getting that wrong can enable the wrong platform behavior on prototype vs production boards.
- The GPIO constants are hardware wiring definitions; changing them would misroute every consumer.

## Test/Build Signals
- Key build signals are `CONFIG_OLPC` and `CONFIG_OLPC_XO1_PM`.
- Successful board detection and GPIO-driven platform behavior are the practical runtime checks.
