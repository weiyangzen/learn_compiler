# Research: sources/linux/arch/x86/include/asm/prom.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `add_dtb`, `x86_of_pci_init`, `x86_flattree_get_config`
- Notable macros/constants: `_ASM_X86_PROM_H`, `of_ioapic`
- External variables/state: `of_ioapic`, `initial_dtb`, `cmd_line`

## Control Flow
The header exposes entry points such as `add_dtb`, `x86_of_pci_init`, `x86_flattree_get_config`, `add_dtb` that other x86 code calls as part of its runtime path. Inline helpers like `add_dtb`, `x86_of_pci_init`, `x86_flattree_get_config` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_PROM_H`, `of_ioapic` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/of.h`, `linux/types.h`, `linux/pci.h`, `asm/irq.h`, `linux/atomic.h`, `asm/setup.h`
- External state surfaced here: `of_ioapic`, `initial_dtb`, `cmd_line`

## Integration Points
- Acts as the call boundary for implementation units that provide `add_dtb`, `x86_of_pci_init`, `x86_flattree_get_config`, `add_dtb`.
- Shares global architecture state such as `of_ioapic`, `initial_dtb`, `cmd_line` across boot, scheduler, MM, or trap-handling code.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere prom.h is included.
- Link/build signal: providers and callers of `add_dtb`, `x86_of_pci_init`, `x86_flattree_get_config`, `add_dtb` must still agree on prototypes and calling convention.
