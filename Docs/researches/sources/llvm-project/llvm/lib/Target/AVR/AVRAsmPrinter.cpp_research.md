# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRAsmPrinter.cpp

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRAsmPrinter.cpp`
Purpose: lowers AVR machine instructions/constants into GAS-style AVR assembly and emits target-specific assembler metadata.

Important symbols/configuration: `AVRAsmPrinter` overrides operand printing, inline-asm operand/memory formatting, `emitInstruction`, `lowerConstant`, ctor/dtor emission, finalization, and start-of-file symbol assignments. `lowerConstant` wraps program-memory globals in `AVRMCExpr::create(AVR::S_PM, ...)`. `emitStartOfAsmFile` emits aliases like `__tmp_reg__`, `__zero_reg__`, `__SREG__`, `__SP_H__`, `__SP_L__`, `__EIND__`, `__RAMPZ__` based on subtarget capabilities.

Dependencies/integration: depends on `AVRMCInstLower`, `AVRInstPrinter`, `AVRSubtarget`, object-file lowering, and MC streamer APIs. `doFinalization` inspects ELF sections to decide whether to export `__do_copy_data` and `__do_clear_bss`, which ties backend output to AVR CRT startup behavior.

Risks/study notes: inline-asm extra-code handling only supports uppercase `A`-`Z` byte selectors and assumes specific operand layouts via `InlineAsm::Flag`. `PrintAsmMemoryOperand` hard-codes only `X/Y/Z` pointer register pairs and asserts otherwise. Finalization logic infers runtime init needs from section-name prefixes; section naming changes could silently affect startup semantics.
