# Research: sources/linux/tools/perf/util/annotate-arch/annotate-x86.c

## Purpose
This file provides x86 architecture integration for perf annotate. It supplies a sorted mnemonic table, parses cpuid for macro-fusion behavior, configures x86 objdump syntax, and, when libdw is available, implements the main x86 type-state transfer logic used by data-type annotation.

## Important APIs/data structures
`arch__new_x86()` constructs the x86 `struct arch`. `x86__instructions` is the static instruction table mapping mnemonics to shared operation handlers. `x86__cpuid_parse()` sets CPU family/model and selects `amd__ins_is_fused()` or `intel__ins_is_fused()`. Under `HAVE_LIBDW_SUPPORT`, `update_insn_state_x86()` updates `struct type_state` registers and stack slots using `annotated_insn_loc`, `type_state_reg`, and DWARF DIE helpers.

## Control flow
Construction parses cpuid, installs the sorted instruction table, sets x86 objdump characters (`#`, `%`, `(`, `$`), sets AT&T suffixes `bwlq`, and optionally installs the type-state callback. Fusion helpers reject `jmp` as the second instruction and then apply family/model rules for cmp/test or ALU plus branch fusion. The type-state callback first handles calls by invalidating caller-saved registers unless DWARF lifetime says to keep them, and by assigning return types to the return register. It then handles `add`/`sub` pointer or constant offset changes, `lea` address formation, arithmetic invalidation of pointer registers, `xor reg,reg` zeroing, and the four major `mov` cases: register-to-register, memory-to-register, register-to-memory, and unhandled memory-to-memory.

## Dependencies
This file depends heavily on `annotate-data.h`, `disasm.h`, DWARF helpers from debuginfo code, map/dso/symbol helpers, and `string2.h` for `strstarts()`. It calls functions such as `annotate_get_insn_location()`, `annotate_calc_pcrel()`, `get_global_var_type()`, `get_global_var_info()`, `find_stack_state()`, `findnew_stack_state()`, and `set_stack_state()`.

## Integration points
The instruction table is used by generic disassembly parsing. `arch->ins_is_fused` supports `hist_entry__get_data_type()` retrying a previous fused memory instruction. `arch->update_insn_state` is called from `annotate-data.c` while walking basic blocks, making x86 the richest provider of typed memory access tracking, including stack locals, globals, per-cpu variables, stack canaries, return values, and copied register types.

## Risks
The mnemonic table must remain sorted; debug builds assert this, but release builds rely on maintenance discipline. The type-state logic is x86 AT&T syntax-specific and depends on shared operand parsing correctly filling memory/reference fields. Per-cpu and canary handling encode kernel-specific offsets and `%gs` assumptions. Complex addressing, vector operations, and memory-to-memory transfers are only partially modeled. `copied_from` is `u8` while invalidation sets `-1`, relying on sentinel behavior that should be treated carefully.

## Test/build signals
Build with and without libdw should pass. Debug builds validate instruction table ordering. Runtime tests should cover cpuid strings for Intel and AMD, fused cmp/test plus branch data-type lookup, calls with and without return type, pointer `add/sub`, `lea`, register and memory `mov`, `%gs` stack canary and per-cpu access, and pointer-invalidating arithmetic.
