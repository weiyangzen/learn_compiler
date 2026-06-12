# Research: sources/linux/arch/mips/sni/Makefile

## Purpose
Defines build composition for `sources/linux/arch/mips/sni/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `obj-y` = `irq.o reset.o setup.o a20r.o rm200.o pcimt.o pcit.o time.o`
- `obj-$(CONFIG_EISA)` = `eisa.o`

## Control Flow
- Build flow is declarative rather than procedural: `obj-y` drives `irq.o reset.o setup.o a20r.o rm200.o pcimt.o pcit.o time.o`; `obj-$(CONFIG_EISA)` drives `eisa.o`.

## Dependencies
- Build-time dependencies are gated by: `CONFIG_EISA`.

## Integration Points
- Build integration: `obj-y` attaches `irq.o reset.o setup.o a20r.o rm200.o pcimt.o pcit.o time.o` to the active build graph.
- Build integration: `obj-$(CONFIG_EISA)` attaches `eisa.o` to the active build graph.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Build participation is explicit through `obj-y`, `obj-$(CONFIG_EISA)`.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
