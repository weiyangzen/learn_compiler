# Research: sources/linux/arch/x86/include/asm/suspend.h

## Purpose
Provides a thin wrapper/ABI header for suspend/restore CPU context. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `relocate_restore_code`, `restore_image`
- External variables/state: `__visible`, `jump_address_phys`

## Control Flow
The header exposes entry points such as `relocate_restore_code`, `restore_image`, `relocate_restore_code`, `restore_image` that other x86 code calls as part of its runtime path.

## Dependencies
- Includes: `asm/suspend_32.h`, `asm/suspend_64.h`
- External state surfaced here: `__visible`, `jump_address_phys`

## Integration Points
- Acts as the call boundary for implementation units that provide `relocate_restore_code`, `restore_image`, `relocate_restore_code`, `restore_image`.
- Shares global architecture state such as `__visible`, `jump_address_phys` across boot, scheduler, MM, or trap-handling code.

## Risks
- Risk is mostly contractual: even small declaration changes can break downstream users that are not visible in this file alone.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere suspend.h is included.
- Link/build signal: providers and callers of `relocate_restore_code`, `restore_image`, `relocate_restore_code`, `restore_image` must still agree on prototypes and calling convention.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
