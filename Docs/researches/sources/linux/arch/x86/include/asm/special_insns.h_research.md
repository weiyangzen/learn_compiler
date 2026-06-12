# Research: sources/linux/arch/x86/include/asm/special_insns.h

## Purpose
Provides a declaration-heavy architecture header for low-level CPU instruction wrappers. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `native_write_cr0`, `native_write_cr4`, `native_read_cr0`, `native_read_cr2`, `native_write_cr2`, `__native_read_cr3`, `native_write_cr3`, `native_read_cr4`, `rdpkru`, `wrpkru`, `wbinvd`, `wbnoinvd`, ...
- Notable macros/constants: `_ASM_X86_SPECIAL_INSNS_H`, `ASM_WBNOINVD`, `nop`

## Control Flow
The header exposes entry points such as `native_write_cr0`, `native_write_cr4` that other x86 code calls as part of its runtime path. Inline helpers like `native_read_cr0`, `native_read_cr2`, `native_write_cr2`, `__native_read_cr3`, `native_write_cr3` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SPECIAL_INSNS_H`, `ASM_WBNOINVD`, `nop` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/nops.h`, `asm/processor-flags.h`, `linux/errno.h`, `linux/irqflags.h`, `linux/jump_label.h`, `asm/paravirt.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `native_write_cr0`, `native_write_cr4`.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere special_insns.h is included.
- Link/build signal: providers and callers of `native_write_cr0`, `native_write_cr4` must still agree on prototypes and calling convention.
