# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/Makefile

## Purpose
This Makefile builds the Mellanox firmware flashing helper library when `CONFIG_MLXFW` is enabled and lists its component objects.

## Important APIs And Data Structures
- `obj-$(CONFIG_MLXFW) += mlxfw.o` creates the composite object.
- `mlxfw-objs := mlxfw_fsm.o mlxfw_mfa2_tlv_multi.o mlxfw_mfa2.o` lists the FSM and MFA2 parser components.
- Standard kbuild composite-object behavior links the shared helper.

## Control Flow
When the Kconfig symbol is enabled, kbuild compiles the three objects and links them into `mlxfw.o`. If disabled, consumers include only the stub from `mlxfw.h` and these sources are not built.

## Dependencies
- `CONFIG_MLXFW` from the directory Kconfig.
- Source files implementing firmware FSM operations and MFA2 parsing.
- Consumer drivers that link to `mlxfw_firmware_flash()` when the helper is reachable.

## Integration Points
- Provides the object containing the exported `mlxfw_firmware_flash()` symbol.
- Links internal MFA2 parser helpers used by the FSM implementation.
- Module/built-in placement must align with consumer driver build mode.

## Risks
- Removing `mlxfw_mfa2_tlv_multi.o` or `mlxfw_mfa2.o` would break parser symbol resolution.
- Adding new parser/FSM source files requires updating this object list.
- Composite object naming affects module packaging and symbol export availability.

## Test/Build Signals
- `CONFIG_MLXFW=m` should produce the firmware helper module/object.
- `CONFIG_MLXFW=y` should link cleanly into built-in consumers.
- Disabled builds should still compile consumers through the stub path.
