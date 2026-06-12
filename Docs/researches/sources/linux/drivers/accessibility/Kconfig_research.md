# Research: sources/linux/drivers/accessibility/Kconfig

## Purpose
This Kconfig file defines the top-level Accessibility submenu under `drivers/` and gates whether accessibility-related drivers are visible in configuration. It also introduces the braille console option and includes the Speakup configuration subtree.

## Important APIs/Data Structures
- `menuconfig ACCESSIBILITY`: master boolean switch for the entire accessibility submenu.
- `config A11Y_BRAILLE_CONSOLE`: boolean option for braille console support.
- `source "drivers/accessibility/speakup/Kconfig"`: imports the Speakup-specific options only when `ACCESSIBILITY` is enabled.
- Kconfig dependency expressions: `depends on VT` and `depends on SERIAL_CORE_CONSOLE`.

## Control Flow
- The configuration flow starts with `ACCESSIBILITY`; if disabled, all subordinate options are skipped.
- When `ACCESSIBILITY=y`, users may enable `A11Y_BRAILLE_CONSOLE` if virtual terminals and serial console support are present.
- The Speakup menu is conditionally parsed through the `source` statement inside the `if ACCESSIBILITY` block.

## Dependencies
- Depends on the kernel Kconfig language and the parent build system that enters `drivers/accessibility`.
- `A11Y_BRAILLE_CONSOLE` requires `VT` and `SERIAL_CORE_CONSOLE`, coupling the feature to text-console and serial-console infrastructure.
- Pulls in `drivers/accessibility/speakup/Kconfig` as a subordinate dependency tree.

## Integration Points
- Connects user-visible configuration to the `drivers/accessibility/Makefile` object selection.
- Documents the `console=brl,ttyS0` boot argument, which links configuration-time enablement to runtime activation of the braille console path.
- Serves as the single entry point that exposes Speakup and braille features in `menuconfig`.

## Risks
- `ACCESSIBILITY` itself adds no code, so users may assume support exists after enabling only the top-level symbol when it does not.
- The braille console option is tightly scoped to a serial-console-backed device, so the help text may overpromise general braille support if read casually.
- Because Speakup is only sourced inside `if ACCESSIBILITY`, downstream configs disappear entirely when the top-level symbol is off, which can confuse defconfig maintenance.

## Test/Build Signals
- The file is build-significant even though it contains no C code: it controls whether `CONFIG_A11Y_BRAILLE_CONSOLE` and `CONFIG_SPEAKUP` are emitted into `.config`.
- Help text provides the runtime signal for braille activation via the kernel command line.
- Successful integration is observable indirectly through `drivers/accessibility/Makefile`, which keys object inclusion off the symbols declared here.
