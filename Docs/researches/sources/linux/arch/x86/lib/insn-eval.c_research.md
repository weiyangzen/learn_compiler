# Research: sources/linux/arch/x86/lib/insn-eval.c

## Purpose
Implements semantic evaluation helpers on top of decoded x86 instructions: segment resolution, register-offset mapping, effective-address calculation, instruction fetching from userspace, MMIO classification, and conservative NOP recognition.

## Important APIs/Data Structures
- Central types include `enum reg_type`, `struct insn`, and `struct pt_regs`.
- Public helpers include `insn_has_rep_prefix()`, `pt_regs_offset()`, `insn_get_seg_base()`, `insn_get_code_seg_params()`, `insn_get_modrm_{rm,reg}_off()`, `insn_get_modrm_reg_ptr()`, `insn_get_addr_ref()`, `insn_get_effective_ip()`, `insn_fetch_from_user{,_inatomic}()`, `insn_decode_from_regs()`, `insn_decode_mmio()`, and `insn_is_nop()`.
- Internals model segment selector/base/limit resolution and 16/32/64-bit effective-address forms.

## Control Flow
- Prefix and operand interpretation starts by classifying string instructions and REP prefixes, then resolves segment overrides or defaults according to execution mode.
- Address evaluation splits into helper paths for ModRM-direct, 16-bit address forms, SIB-based addressing, and 32/64-bit effective addresses, then combines them with segment base/limit checks.
- User-fetch helpers derive an effective IP from the code segment and copy instruction bytes into a fixed-size buffer.
- MMIO decode is a targeted opcode classifier for MOV/MOVS/MOVSX/MOVZX families; NOP recognition is intentionally conservative and rejects false positives.

## Dependencies
- Includes descriptor-table, instruction-decoder, LDT, MSR, vm86, ratelimit, and MM context headers.
- Relies on `insn.c` decoding state, x86 register-layout macros, and architectural segment semantics.

## Integration Points
- Used by subsystems that need to inspect or emulate faulting/user instructions, such as MMIO emulation, uprobes, and exception handling.
- Sits on top of `insn.c` and `inat.c` as the semantic half of the decoder stack.

## Risks
- This file encodes a large amount of x86 mode-specific behavior; mistakes can miscompute user addresses, segment bases, or MMIO widths.
- LDT and segment descriptor access paths are context-sensitive and can fail in atomic/NMI-inappropriate contexts.
- Conservative NOP detection must avoid false positives because some callers treat recognized instructions as safely ignorable.

## Test/Build Signals
- Pure C but heavily architecture-specific; most validation is indirect through emulation, uprobe, and exception-handling tests.
- Ratelimited warnings and explicit `-EINVAL` paths provide runtime diagnostics for malformed or unsupported decodes.
