# Research: sources/linux/tools/perf/util/annotate-arch/annotate-powerpc.c

## Purpose
This file provides PowerPC-specific perf annotate support. It classifies branch/call/return mnemonics, identifies raw PowerPC memory and arithmetic instructions for operand-location parsing, and optionally updates DWARF data-type tracking state for register moves under libdw.

## Important APIs/data structures
`arch__new_powerpc()` initializes the PowerPC `struct arch`, enables raw assembly display, installs `powerpc__associate_instruction_ops()`, and, with libdw, installs `update_insn_state_powerpc()`. `check_ppc_insn()` inspects `disasm_line.raw.raw_insn` using `PPC_OP`, `PPC_21_30`, and `PPC_22_30`. `insn_offset` tables describe opcode/XO-form values for memory and arithmetic instructions. `load_store_ops` and `arithmetic_ops` provide parse and formatting callbacks.

## Control flow
Mnemonic association handles branch-like names starting with `b`, excluding non-branches such as `bcd`, `brinc`, and `bper`. It treats branch forms ending in link suffixes as calls except `bnl` variants, and forms ending in `lr` as returns. Raw instruction classification first treats opcode values 32-63 as memory operations, then checks opcode 31 X-form memory and arithmetic tables, then checks non-31 arithmetic opcodes. The parse callbacks mark source/target operands as memory or multi-register based on the opcode class. With libdw, `update_insn_state_powerpc()` gets operand locations, adjusts the special `mr` instruction, and copies tracked type state from source to destination registers.

## Dependencies
The file depends on `annotate-data.h` for type-state structs and debug helpers, `disasm.h` for operation tables, `debug.h`, and Linux `bsearch`/array helpers. It relies on `annotate_get_insn_location()` and `get_powerpc_regs()` from shared annotate/disassembly support.

## Integration points
`check_ppc_insn()` is consumed by the shared disassembly path to attach operand semantics when text parsing is insufficient. The libdw state update integrates with `find_data_type_block()` in `annotate-data.c`, allowing PowerPC register copies and arithmetic-derived addresses to help resolve data types for memory samples.

## Risks
The opcode tables must remain sorted for `bsearch()`; unsorted additions silently break classification. The arithmetic parser compares `opcode` against XO-form constants inside an `opcode == 31` block, which appears suspicious because it should likely compare the extracted XO field, not the major opcode. Raw instruction availability is required for meaningful operand extraction. PowerPC instruction coverage is limited to the encoded tables and simple branch-name suffix rules.

## Test/build signals
Build with and without `HAVE_LIBDW_SUPPORT` should compile. Runtime signals include correct annotation of PowerPC branch/call/return mnemonics, recognized opcode-31 load/store instructions, and typed-data tracking across sequences like load, `mr`/`add`, later load. Table tests should verify `bsearch()` hits for representative entries and misses for arithmetic non-memory opcode-31 forms.
