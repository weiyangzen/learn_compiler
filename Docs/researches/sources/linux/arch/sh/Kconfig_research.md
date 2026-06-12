# Research: sources/linux/arch/sh/Kconfig

## Purpose
Defines the main configuration tree for the SuperH architecture, including core architecture
capabilities, CPU family and subtype selection, timer and boot options, SMP, bus support, and links
to subordinate configuration menus.

## Important APIs/Data Structures
Important constructs include `config SUPERH`, the many `select` lines that advertise SH capabilities
to generic subsystems, the `choice` block for processor subtype selection, and sourced submenus such
as `arch/sh/mm/Kconfig`, `arch/sh/Kconfig.cpu`, `arch/sh/boards/Kconfig`, and
`arch/sh/drivers/Kconfig`.

## Control Flow
The control flow is Kconfig-driven rather than executable: selecting `SUPERH` pulls in a large
baseline of generic architecture features, then the user chooses a CPU subtype, which in turn
selects family-level symbols and board eligibility. Later menus configure timer sources, kexec
support, SMP options, boot command-line policy, and bus features such as Maple.

## Dependencies
Depends on Kconfig infrastructure and on many generic subsystem symbols that SH either selects or is
selected by. It also assumes board and CPU feature menus defined in separate SH Kconfig files.

## Integration Points
This file is the primary integration point between the SH port and the rest of the kernel
configuration system. Build rules, platform files, MM code, and driver availability all hinge on the
symbol graph defined here.

## Risks
The biggest risks are configuration combinatorics and stale symbol relationships. Because the file
both selects generic features and gates board support, a wrong dependency can either enable code for
an unsupported CPU or silently hide required architecture capabilities.

## Test/Build Signals
The build/test signals are all configuration-time: menu visibility, satisfiable dependency chains,
and successful defconfig or allmodconfig generation. There are no runtime tests in the file itself.
