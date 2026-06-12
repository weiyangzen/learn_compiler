# Research: sources/linux/arch/mips/sibyte/swarm/Makefile

## Purpose
Defines build composition for `sources/linux/arch/mips/sibyte/swarm/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `obj-y` = `platform.o setup.o rtc_xicor1241.o \`
- `obj-$(CONFIG_I2C_BOARDINFO)` = `swarm-i2c.o`

## Control Flow
- Build flow is declarative rather than procedural: `obj-y` drives `platform.o setup.o rtc_xicor1241.o \`; `obj-$(CONFIG_I2C_BOARDINFO)` drives `swarm-i2c.o`.
- Visible rule edges: `obj-y` <- `= platform.o setup.o rtc_xicor1241.o \`.

## Dependencies
- Build-time dependencies are gated by: `CONFIG_I2C_BOARDINFO`.

## Integration Points
- Build integration: `obj-y` attaches `platform.o setup.o rtc_xicor1241.o \` to the active build graph.
- Build integration: `obj-$(CONFIG_I2C_BOARDINFO)` attaches `swarm-i2c.o` to the active build graph.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Build participation is explicit through `obj-y`, `obj-$(CONFIG_I2C_BOARDINFO)`.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
