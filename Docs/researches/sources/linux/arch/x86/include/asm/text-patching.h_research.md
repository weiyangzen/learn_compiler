# Research: sources/linux/arch/x86/include/asm/text-patching.h

## Purpose
Provides a declaration-heavy architecture header for runtime instruction patching. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `text_poke_early`, `text_poke_apply_relocation`, `text_poke`, `smp_text_poke_sync_each_cpu`, `text_poke_kgdb`, `text_poke_copy`, `text_poke_copy_locked`, `text_poke_set`, `smp_text_poke_int3_handler`, `smp_text_poke_single`, `smp_text_poke_batch_add`, `smp_text_poke_batch_finish`, ...
- Notable macros/constants: `_ASM_X86_TEXT_PATCHING_H`, `TEXT_POKE_MAX_OPCODE_SIZE`, `text_poke_copy`, `INT3_INSN_SIZE`, `INT3_INSN_OPCODE`, `RET_INSN_SIZE`, `RET_INSN_OPCODE`, `CALL_INSN_SIZE`, `CALL_INSN_OPCODE`, `JMP32_INSN_SIZE`, `JMP32_INSN_OPCODE`, `JMP8_INSN_SIZE`, ...
- External variables/state: `after_bootmem`, `text_poke_mm`, `text_poke_mm_addr`

## Control Flow
The header exposes entry points such as `text_poke_early`, `text_poke_apply_relocation`, `text_poke`, `smp_text_poke_sync_each_cpu`, `text_poke_kgdb` that other x86 code calls as part of its runtime path. Inline helpers like `text_opcode_size` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_TEXT_PATCHING_H`, `TEXT_POKE_MAX_OPCODE_SIZE`, `text_poke_copy`, `INT3_INSN_SIZE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`, `linux/stddef.h`, `asm/ptrace.h`
- External state surfaced here: `after_bootmem`, `text_poke_mm`, `text_poke_mm_addr`

## Integration Points
- Acts as the call boundary for implementation units that provide `text_poke_early`, `text_poke_apply_relocation`, `text_poke`, `smp_text_poke_sync_each_cpu`.
- Shares global architecture state such as `after_bootmem`, `text_poke_mm`, `text_poke_mm_addr` across boot, scheduler, MM, or trap-handling code.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere text-patching.h is included.
- Link/build signal: providers and callers of `text_poke_early`, `text_poke_apply_relocation`, `text_poke`, `smp_text_poke_sync_each_cpu` must still agree on prototypes and calling convention.
