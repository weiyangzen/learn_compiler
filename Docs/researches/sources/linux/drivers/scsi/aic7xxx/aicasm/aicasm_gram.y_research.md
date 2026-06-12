# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_gram.y

## Purpose

This file is the main Bison grammar for the `aicasm` sequencer assembler. It parses assembler source files, register definitions, constants, macros, scratch/SCB memory layout, labels, conditionals, critical sections, mode directives, expressions, and sequencer instructions, while directly building symbol metadata and encoded instruction records.

## Important APIs/Data Structures

The `%union` carries numeric values, strings, symbols, symbol references, and expressions. Important static parser state includes `cur_symbol`, `field_symbol`, `scb_or_sram_symbol`, `accumulator`, `mode_ptr`, `allones`, `allzeros`, `none`, `sindex`, `instruction_ptr`, `src_mode`, `dst_mode`, conditional version strings, and mode/enum counters.

Important helper functions include `process_field()`, `initialize_symbol()`, `add_macro_arg()`, `add_macro_body()`, `process_register()`, `format_1_instr()`, `format_2_instr()`, `format_3_instr()`, `test_readable_symbol()`, `test_writable_symbol()`, `type_check()`, `make_expression()`, `add_conditional()`, `add_version()`, `is_download_const()`, and `is_location_address()`.

## Control Flow

The `program` rule accepts a sequence of include directives, metadata directives, register/memory definitions, constants, macro definitions, labels, mode directives, critical-section markers, conditionals, and code instructions. Include rules call `include_file()`. Prefix, patch-argument, and version rules update generated-output metadata.

Register-related rules initialize symbols, assign addresses, sizes, modes, access modes, masks, fields, enums, aliases, and special symbols such as accumulator and mode pointer. SCB and SRAM rules create bounded memory regions and then parse nested register definitions inside them.

Instruction rules translate mnemonic forms into one of three 8-bit instruction encodings. Format 1 covers ALU, moves, clears, carry manipulation, block moves, nops, and returns. Format 2 covers shifts and rotates. Format 3 covers branches, calls, test/cmp conditional branches, and immediate branch forms. Each formatting helper allocates an instruction, validates register permissions and masks, fills bitfields from `aicasm_insformat.h`, handles downloaded constants through the parity bit, and increments `instruction_ptr`.

Conditional rules create nested scopes for `if`, `else if`, and `else`, associate conditions with patch function numbers, and close scopes on `}`. Critical-section rules record instruction ranges. Label rules bind symbols to instruction addresses and mark exported labels.

## Dependencies

The grammar includes queue macros, `aicasm.h`, `aicasm_symbol.h`, and `aicasm_insformat.h`. It depends on scanner tokens from `aicasm_scan.l`, symbol-table functions such as `symtable_get()`, symlist helpers, and allocation/scope functions from `aicasm.c`.

## Integration Points

Bison generates `aicasm_gram.c` and `aicasm_gram.h` from this file. The generated parser is called by `main()` in `aicasm.c`. The macro definition data created here is consumed by the macro invocation scanner/parser. The instruction records and scopes created here are later emitted as C arrays and patch tables by `aicasm.c`.

## Risks

Grammar actions perform semantic work immediately, so parse errors can leave partially initialized global state that must be cleaned by `stop()`. Type checking depends on field/mask symbol references being correctly tracked through expressions. Mode tracking for the mode pointer attempts to evaluate certain writes to update `src_mode` and `dst_mode`; unsupported operations fall through without updating. Forward branch labels are accepted and resolved later, so undefined labels are late errors. The grammar contains two `conditional` rule blocks, which Bison accepts as rule continuations only if syntax remains valid.

## Test/Build Signals

Build signals include successful Bison generation without unexpected conflicts and successful compile of the generated parser. Functional signals include parsing real sequencer sources, rejecting invalid register modes, rejecting writes to undefined bits, resolving labels, emitting correct instruction bytes, producing patch functions for conditionals, recording critical sections, and correctly handling downloaded constants and special accumulator zero semantics.
