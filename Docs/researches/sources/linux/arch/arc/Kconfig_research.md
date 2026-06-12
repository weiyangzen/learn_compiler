# Research: sources/linux/arch/arc/Kconfig

## Purpose
Defines the primary ARC architecture configuration space: ISA choice, CPU family, cache and MMU options, SMP, platform menus, and a long list of generic capability selects.

## Important APIs/Data Structures
- `config ARC`: configuration entry or menu node declared in this file.
- `config LOCKDEP_SUPPORT`: configuration entry or menu node declared in this file.
- `config SCHED_OMIT_FRAME_POINTER`: configuration entry or menu node declared in this file.
- `config GENERIC_CSUM`: configuration entry or menu node declared in this file.

## Control Flow
The file is organized into nested `menu`, `choice`, and `config` blocks. Early symbols establish always-on architecture capabilities, then user-visible sections choose ISA and core type, and later menus refine CPU, SMP, cache, and platform behavior through dependencies and defaults.

## Dependencies
- Configuration coupling: `CONFIG_GENERIC_IRQ_CHIP`.
- Kconfig dependencies and imports appear as `config ARC`, `config LOCKDEP_SUPPORT`, `config SCHED_OMIT_FRAME_POINTER`, `config GENERIC_CSUM`, `config ARCH_FLATMEM_ENABLE`, and `config MMU`.

## Integration Points
Its `CONFIG_*` outputs drive both generic kernel capability selection and ARC-specific compiler/linker behavior in `arch/arc/Makefile` and the rest of the ARC tree.

## Risks
- Mis-specified dependencies or defaults can produce configurations that compile but do not match the intended hardware capabilities.
- User-facing help text and option naming are part of the interface; misleading wording can create persistent configuration errors.

## Test/Build Signals
- Build selection is exposed through Kconfig entries like `config ARC`, `config LOCKDEP_SUPPORT`, `config SCHED_OMIT_FRAME_POINTER`, and `config GENERIC_CSUM`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
