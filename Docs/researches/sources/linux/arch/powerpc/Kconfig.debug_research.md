# Research: sources/linux/arch/powerpc/Kconfig.debug

## Purpose
This file defines PowerPC-specific debug, diagnostics, self-test, and early-debugging configuration options. It layers architecture-specific developer controls on top of generic kernel debug menus.

## Important APIs / Data Structures
Notable symbols include `PPC_DISABLE_WERROR` / `PPC_WERROR`, `HCALL_STATS`, `PPC_EMULATED_STATS`, `CODE_PATCHING_SELFTEST`, `XMON` and related modes, and the `PPC_EARLY_DEBUG` choice tree for BootX, LPAR, 44x, CPM, USB Gecko, OPAL, memory console, and 16550-based early consoles.

## Control Flow
Kconfig evaluation gates options by platform and subsystem support. For example, early-debug console choices only appear when `PPC_EARLY_DEBUG` is enabled, and suboptions are further filtered by platform symbols like `44x`, `PPC_PSERIES`, or `SERIAL_CPM=y`.

## Dependencies
It depends on generic debug symbols such as `DEBUG_KERNEL`, `DEBUG_FS`, `KUNIT`, `JUMP_LABEL`, and platform-specific symbols from the broader PowerPC Kconfig tree.

## Integration Points
`PPC_WERROR` is consumed by `arch/powerpc/Kbuild`. `XMON` controls inclusion of the `xmon/` subtree. Early-debug options influence low-level console code and boot-time diagnostics. Self-test symbols feed dedicated validation code in other PowerPC files.

## Risks
The file exposes several options that can prevent booting if misconfigured, especially the early-debug console choice. It also allows disabling `-Werror`, which can mask real regressions in architecture code if used casually.

## Test / Build Signals
Config visibility under different platforms is the first signal. Build outputs should include or exclude xmon, self-tests, and early-debug code according to chosen symbols, and boot-time behavior should match the selected early console path.
