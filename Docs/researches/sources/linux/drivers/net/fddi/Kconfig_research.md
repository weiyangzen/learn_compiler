# Research: sources/linux/drivers/net/fddi/Kconfig

## Purpose
This Kconfig fragment defines the FDDI driver menu and the selectable DEC/Digital/SysKonnect FDDI adapter drivers. It gates FDDI support by bus families and exposes individual adapter prompts.

## Important APIs and Data Structures
- `config FDDI` is a tristate umbrella option that depends on `PCI || EISA || TC`.
- `config DEFZA` enables DEC FDDIcontroller 700/700-C TURBOchannel support and depends on `FDDI && TC`.
- `config DEFXX` enables Digital DEFTA/DEFEA/DEFPA support and depends on `FDDI && (PCI || EISA || TC)`.
- `config SKFP` enables SysKonnect FDDI PCI support, depends on `FDDI && PCI`, and selects `BITREVERSE`.

## Control Flow
When `FDDI` is enabled, Kconfig shows the individual FDDI adapter choices. Each driver can be built in, modular, or omitted according to its tristate value and bus dependencies. If `FDDI` is disabled or the required bus type is unavailable, the driver prompts are hidden.

## Dependencies
The fragment depends on PCI, EISA, or TURBOchannel bus support for the top-level FDDI option. Individual driver dependencies mirror their hardware buses. `SKFP` selects `BITREVERSE`, reflecting a helper dependency used by that driver subtree.

## Integration Points
The sibling Makefile consumes `CONFIG_DEFXX`, `CONFIG_DEFZA`, and `CONFIG_SKFP` to build `defxx.o`, `defza.o`, or the `skfp/` subdirectory. Help text points readers to the SysKonnect driver documentation under `Documentation/networking/device_drivers/fddi/skfp.rst`.

## Risks
Because `FDDI` itself is tristate, built-in versus module combinations with child drivers must stay valid. Incorrect bus dependencies could expose drivers where their bus APIs are missing or hide them on valid systems. Documentation paths can drift independently of build logic.

## Test and Build Signals
Configuration tests should verify prompt visibility for PCI-only, EISA-only, TC-only, and no-bus builds. Build outputs should match the selected child symbols: `defza`, `defxx`, or `skfp`. No direct runtime behavior is implemented in this file.
