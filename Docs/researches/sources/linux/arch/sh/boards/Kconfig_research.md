# Research: sources/linux/arch/sh/boards/Kconfig

## Purpose
Defines the board-support menu for SuperH, mapping CPU subtypes to eligible boards and selecting
board-level features such as device-tree support, clocks, or platform-specific drivers.

## Important APIs/Data Structures
Important symbols include `SH_DEVICE_TREE`, `SH_CUSTOM_CLK`, many concrete board options such as
`SH_SH7757LCR`, `SH_POLARIS`, `SH_SH2007`, `SH_MAGIC_PANEL_R2`, and the subordinate `source` lines
for mach-group Kconfigs. The nested `menu "Magic Panel R2 options"` exposes a board-local revision
selector.

## Control Flow
The control flow is a standard Kconfig decision tree: once a CPU subtype is selected, only
compatible boards become visible, and choosing one board may in turn select support subsystems like
OF, timers, or legacy clock APIs. Some boards are grouped under mach-specific child Kconfigs, while
others are single-file platforms handled directly in `boards/`.

## Dependencies
Depends on CPU subtype symbols from `arch/sh/Kconfig` and on generic subsystem symbols like `OF`,
`COMMON_CLK`, and `HAVE_LEGACY_CLK`. It is also paired with `boards/Makefile`, which turns the
selected symbols into compiled objects.

## Integration Points
Integration is at the platform boundary: board files, mach directories, clock code, and driver
expectations all key off the symbols defined here. It is the main selector layer between generic SH
support and concrete evaluation boards or products.

## Risks
The main risks are stale dependency chains and accidental over-selection. Because many boards encode
fixed wiring assumptions, exposing a board on the wrong CPU subtype could compile but fail badly at
boot time.

## Test/Build Signals
Build signals are menu visibility and the resulting `CONFIG_SH_*` symbols that drive
`boards/Makefile`. There are no tests in the file itself.
