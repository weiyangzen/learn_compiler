# Research: sources/llvm-project/lldb/test/API/functionalities/disassembler-variables/live_across_call.s

## Purpose
This assembly file is a hand-authored debuggee fixture for `disassembler-variables`. It gives the disassembler-variable test exact instruction, label, and debug-info conditions to inspect.
It has 372 lines and sits beside these listed files: `Makefile, TestVariableAnnotationsDisassembler.py, d_original_example.s, live_across_call.s, loop_reg_rotate.s, regs_fp_params.s`.

## Important APIs and Data Structures
- Labels/functions: `live_across_call`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.Ltmp2`, `.Ltmp3`, `.Ltmp4`, `.Lfunc_end0`, `.Ldebug_list_header_start0`, `.Lloclists_table_base0`, `.Ldebug_loc0`, `.Ldebug_loc1`, `.Ldebug_list_header_end0`, `.Lcu_begin0`, `.Ldebug_info_start0`, `.Ldebug_info_end0`, `.Lstr_offsets_base0`, `.Linfo_string0`, `.Linfo_string1`, `.Linfo_string2`, `.Linfo_string3`, `.Linfo_string4`, `.Linfo_string5`, `.Linfo_string6`, `.Linfo_string7`
- Assembler/debug directives: `.Laddr_table_base0`, `.Lcu_begin0`, `.Ldebug_addr_end0`, `.Ldebug_addr_start0`, `.Ldebug_info_end0`, `.Ldebug_info_start0`, `.Ldebug_list_header_end0`, `.Ldebug_list_header_start0`, `.Ldebug_loc0`, `.Ldebug_loc1`, `.Lfunc_begin0`, `.Lfunc_end0`, `.Linfo_string0`, `.Linfo_string1`, `.Linfo_string2`, `.Linfo_string3`, `.Linfo_string4`, `.Linfo_string5`, `.Linfo_string6`, `.Linfo_string7`, `.Linfo_string8`, `.Lline_table_start0`, `.Lloclists_table_base0`, `.Lstr_offsets_base0`, `.Ltmp0`
- Instruction mnemonics observed: `pushq`, `movq`, `subq`, `movl`, `callq`, `addl`, `addq`, `popq`, `retq`

## Control Flow
- Assembler control flow is label-directed; the test disassembles known code ranges around labels such as `live_across_call`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.Ltmp2`, `.Ltmp3`, `.Ltmp4`, `.Lfunc_end0`.

## Dependencies
- The assembly depends on the platform assembler/debug-info expectations encoded in the companion test and Makefile.

## Integration Points
- Assembled as a precise binary fixture for the adjacent disassembler-variable Python test.

## Risks
- Instruction encodings, labels, and debug directives are exact test inputs; assembler or architecture expectation changes can invalidate disassembly annotations.

## Test and Build Signals
- Assembly/disassembly signal comes from labels `live_across_call`, `.Lfunc_begin0`, `.Ltmp0`, `.Ltmp1`, `.Ltmp2`, `.Ltmp3`, `.Ltmp4`, `.Lfunc_end0`, `.Ldebug_list_header_start0`, `.Lloclists_table_base0` and directives `.Laddr_table_base0`, `.Lcu_begin0`, `.Ldebug_addr_end0`, `.Ldebug_addr_start0`, `.Ldebug_info_end0`, `.Ldebug_info_start0`, `.Ldebug_list_header_end0`, `.Ldebug_list_header_start0`, `.Ldebug_loc0`, `.Ldebug_loc1`.
