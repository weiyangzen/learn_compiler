# Research: sources/llvm-project/lldb/test/API/functionalities/disassembler-variables/regs_mixed_params.s

## Purpose
It defines `regs_mixed_params`, mixing integer and SSE double arguments so disassembly-variable rendering must track general-purpose and XMM register locations. In the listed subset, it participates in hand-authored x86_64 assembly and DWARF coverage for disassembler variable annotation from register locations.

## Important APIs/data structures
Important structures are assembler labels, call-frame directives, line table records, and DWARF entries such as `regs_mixed_params`, `DW_OP_LLVM_entry_value`, `DW_OP_reg`, `DW_OP_entry_value`, `DW_OP_stack_value`, `DW_TAG_compile_unit`, `DW_AT_producer`, `DW_AT_language`, `DW_AT_name`, `DW_AT_str_offsets_base`, `DW_AT_stmt_list`, `DW_AT_comp_dir`. These encode formal parameters, register locations, loclists, and compile-unit metadata directly.

## Control Flow
Control enters the global function label, establishes a normal frame, executes register-only arithmetic or marker instructions, and returns. Instruction families visible in the fixture include `pushq`, `movq`, `addl`, `cvtsi2sd`, `movapd`, `addsd`, `popq`, `retq`; separate DWARF sections describe how source variables map across that flow.

## Dependencies
Dependencies are assembler and DWARF section semantics, including sections `.debug_loclists`, `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`. The file is intentionally standalone so byte-level debug metadata remains predictable.

## Integration Points
Integration point is the disassembler-variable test data path: the object assembled from this file gives LLDB stable instructions and DWARF register-location records to annotate during disassembly.

## Risks
Primary risks: small assembler or DWARF encoding changes can invalidate register-location expectations.

## test/build signals
Build signal is successful assembly into an object with preserved DWARF sections. Test signal is LLDB disassembly showing variables from register, entry-value, constant, or undefined locations as intended.
