# Research: sources/linux/arch/arm64/kernel/module.c

## Purpose
Implements the arm64 ELF RELA relocation engine for loadable modules, plus architecture-specific finalization such as alternatives, dynamic SCS patching, and ftrace trampoline PLT initialization.

## Important APIs/Data Structures
Major entry points are `apply_relocate_add()`, `module_finalize()`, `module_arch_freeing_init()`, `module_alloc()`, and the internal relocation helpers `reloc_data()`, `reloc_insn_movw()`, `reloc_insn_imm()`, and `reloc_insn_adrp()`. It also initializes ftrace trampoline PLTs through `module_init_ftrace_plt()`.

## Control Flow
The relocation engine walks every RELA entry, computes `S+A` for the target symbol, selects the correct relocation helper based on the ELF relocation type, writes the patched data or instruction encoding, and checks for overflows where required. Call/JUMP26 relocations retry through `module_emit_plt_entry()` when the direct branch is out of range. Finalization then applies alternatives, optionally patches dynamic SCS metadata, and seeds the dedicated ftrace PLT slots.

## Dependencies
Depends on arm64 instruction encoding helpers, alternative patching, module-PLT support, optional KASAN/SCS/moduleloader features, and the generic ELF/module infrastructure.

## Integration Points
This is the architecture-specific loader backend used whenever an arm64 module is linked and activated. It cooperates directly with `module-plts.c`, alternatives, dynamic ftrace, and optional dynamic SCS patching.

## Risks
Relocation overflow handling and signed/unsigned interpretation are subtle, especially for PREL relocations. ADRP erratum workarounds and PLT fallback must stay consistent with section pre-sizing. Any bad relocation write corrupts executable text or data at load time.

## Test/Build Signals
Runtime errors identify unsupported relocation types or relocation overflows. Build signals are the config-gated ftrace and dynamic-SCS finalization blocks.
