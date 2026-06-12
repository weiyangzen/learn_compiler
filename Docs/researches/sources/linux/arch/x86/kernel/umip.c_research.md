# Research: sources/linux/arch/x86/kernel/umip.c

## Purpose
This file emulates user-mode execution of UMIP-protected x86 instructions so legacy applications can continue to function without exposing real kernel descriptor-table or control-register information.

## Important APIs/data structures
- Instruction identifiers `UMIP_INST_SGDT`, `UMIP_INST_SIDT`, `UMIP_INST_SMSW`, `UMIP_INST_SLDT`, `UMIP_INST_STR`.
- `umip_printk()`: rate-limited diagnostic logger that includes task identity and register context.
- `identify_insn()`: decodes `0f 00`/`0f 01` plus ModRM to determine whether the faulting instruction is emulatable.
- `emulate_umip_insn()`: writes dummy results into a buffer, handling memory-vs-register operands and 32-bit vs 64-bit sizes.
- `fixup_umip_exception()`: top-level fault fixup path used from trap handling.

## Control flow
- `fixup_umip_exception()` first rejects the case unless `X86_FEATURE_UMIP` is enabled and a valid `pt_regs` was provided.
- It fetches instruction bytes from user space, decodes them with `insn_decode_from_regs()`, and classifies the instruction with `identify_insn()`.
- `emulate_umip_insn()` synthesizes dummy GDT/IDT bases, CR0 state, LDT selector, or TSS selector depending on the instruction and operand kind.
- If the operand is a register, the code computes the saved-register slot within `pt_regs` and patches it directly. If the operand is memory, it computes the segmented user address with `insn_get_addr_ref()` and `copy_to_user()`s the result.
- If copying to user memory fails, `force_sig_info_umip_fault()` converts the outcome into a synthetic `SIGSEGV` with page-fault style metadata and reports it conditionally.
- On success, `regs->ip` is advanced by `insn.length` so execution resumes after the emulated instruction.

## Dependencies
- x86 instruction decode/evaluation helpers (`asm/insn.h`, `asm/insn-eval.h`), trap/register definitions, and user-access primitives.
- LDT state is consulted through `current->mm->context.ldt` when `CONFIG_MODIFY_LDT_SYSCALL` is enabled.
- `CR0_STATE`, `GDT_ENTRY_TSS`, and `GDT_ENTRY_LDT` constants anchor the dummy values to architecture conventions.

## Integration points
- The sole externally visible function is `fixup_umip_exception()`, which is intended to be called from the general-protection-fault path.
- Logging is intentionally rate-limited because the file expects repeated faults from user compatibility layers such as Wine or DOSEMU-like software.
- The use of segmented address evaluation shows this code integrates with 32-bit compatibility and LDT-heavy processes, not just flat 64-bit tasks.

## Risks
- The implementation intentionally preserves compatibility by exposing fake architectural state; that means behavior must remain consistent enough for user-space consumers that probe these instructions.
- Wrong operand decoding or segmented-address handling would corrupt user register state or signal the wrong fault.
- Only a narrow subset of opcodes is emulated; decode ambiguity around register forms of nearby system instructions is handled conservatively, but future ISA extensions could complicate those assumptions.

## Test/build signals
- Runtime logs identify UMIP instruction usage and emulation copy failures.
- Success is observable by faulting user programs continuing past `#GP` without receiving `SIGSEGV`.
- Feature gating on `X86_FEATURE_UMIP` means coverage depends on both hardware support and enabled kernel handling paths.
