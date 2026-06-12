# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/x86/x86AssemblyInspectionEngine.cpp

## Purpose
This file implements byte-pattern inspection for i386 and x86_64 function prologues/epilogues. It creates or augments `UnwindPlan` rows by recognizing stack-pointer changes, frame-pointer setup/teardown, saved nonvolatile registers, branches, returns, and first non-prologue boundaries.

## Important APIs and Data Structures
Important methods include both `Initialize` overloads, `GetNonCallSiteUnwindPlanFromAssembly`, `AugmentUnwindPlanFromCallSite`, and `FindFirstNonPrologueInstruction`. The engine tracks machine-to-LLDB register mappings in `m_reg_map`, architecture state in `m_cpu` and `m_wordsize`, current instruction bytes in `m_cur_insn`, and an LLVM C disassembler context in `m_disasm_context`.

Pattern helpers recognize pushes, pops, `mov rsp/rbp`, `sub/add rsp`, `lea` stack changes, `leave`, `ret`, `call 0`, PC-relative branches, nonlocal branches, and register spills to local stack frame slots.

## Control flow
Initialization selects i386 or x86_64, populates machine register names, maps them to LLDB register numbers, and marks the register map initialized. Non-call-site unwind generation starts with a default row where CFA is stack pointer plus word size and PC is at CFA minus word size. It scans instructions sequentially, updates CFA/AFA rules and saved-register locations on recognized patterns, appends rows when state changes, and preserves the completed prologue state so mid-function epilogues can be followed by reinstated CFI.

Call-site augmentation validates the original plan, scans instructions between existing rows, inserts rows for stack changes or epilogue patterns, and marks the plan as assembly-augmented if changed. First-non-prologue detection advances past recognized prologue instructions until an unknown instruction is found.

## Dependencies
The implementation depends on LLVM's C disassembler API, LLDB `AddressRange`, `UnwindPlan`, `RegisterContext`, `ArchSpec`, and register-numbering constants. It uses local byte extraction helpers for little-endian immediates.

## Integration points
`UnwindAssembly_x86` owns and initializes this engine. The engine consumes raw function bytes read by the plugin wrapper and emits LLDB register-kind unwind rules. It also supports callers that provide a vector of register names and LLDB numbers instead of a live `RegisterContext`.

## Risks
The analysis is heuristic and byte-pattern based, so unusual compiler output, hand-written assembly, unsupported stack realignment forms, or unrecognized instructions can stop or degrade analysis. Some register volatility assumptions are ABI-dependent and hardcoded. `instruction_length` returns true even if disassembly fails, leaving callers to check zero length. Branch and epilogue inference must avoid misidentifying tail calls or local jumps.

## Test/Build Signals
Build signals require LLVM disassembler components. Runtime tests should cover 32-bit and 64-bit prologues, stack realignment with AFA, callee-saved register pushes and stores, `leave`/`ret` epilogues, mid-function epilogues, call-next-instruction PIC idioms, local and nonlocal branch handling, and first non-prologue detection.
