# Research: sources/linux/arch/riscv/kernel/image-vars.h

## Purpose
Provides linker-script-only symbol aliases needed by the EFI stub to access selected kernel symbols under a separate `__efistub_` namespace.

## Important APIs/Data Structures
- Guarded by `LINKER_SCRIPT` and `CONFIG_EFI`.
- Defines aliases such as `__efistub__start`, `__efistub__start_kernel`, `__efistub__end`, `__efistub__edata`, and `__efistub___init_text_end`.
- Optionally aliases `sysfb_primary_display`.

## Control Flow
No runtime flow exists; these are linker assignments evaluated while building `vmlinux.lds.S`.

## Dependencies
Depends on the final kernel image symbol set and EFI-specific consumers such as the PE header/stub code.

## Integration Points
Couples the main kernel image to EFI stub code and `efi-header.S` without exporting the entire kernel symbol namespace directly.

## Risks
- The file explicitly warns that only safe, position-independent text symbols should be aliased; expanding it carelessly could break EFI stub execution at a relocated address.

## Test/Build Signals
- Fails compilation intentionally if included outside linker-script context.
- Only meaningful under `CONFIG_EFI`.
