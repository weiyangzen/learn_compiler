# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm.c

## Purpose

This file is the main driver for the `aicasm` firmware assembler. It parses command-line options, initializes global assembler state, invokes the generated parser, processes conditional patch scopes, resolves forward branches, emits sequencer bytecode and patch metadata, optionally dumps register information, optionally produces source listings, and handles cleanup on success or failure.

## Important APIs/Data Structures

The main local data structure is `patch_t`, which records a patch function number, the instruction address where a patch begins, the number of instructions to skip, and the number of patch table entries to skip. Global queues include `seq_program` for generated instructions, `patches` for emitted patch metadata, `cs_tailq` for critical sections, `scope_stack` for conditional scopes, `search_path` for include paths, and `patch_functions` for generated condition functions.

Important functions are `main()`, `back_patch()`, `output_code()`, `output_listing()`, `dump_scope()`, `emit_patch()`, `check_patch()`, `stop()`, `seq_alloc()`, `cs_alloc()`, `scope_alloc()`, and `process_scope()`.

## Control Flow

`main()` initializes queues, creates a root scope, parses options, opens requested output files, validates option combinations, opens the symbol table, includes the source file, and calls `yyparse()`. On successful parse, it verifies the scope stack, processes the root scope, recursively dumps scope patches, back-patches unresolved branch labels, writes code, dumps registers, and emits listings as requested.

Instruction allocation is append-only through `seq_alloc()`, which records the source line for listings. Conditional scopes are created by grammar actions through `scope_alloc()` and later processed by `process_scope()`, which walks nested scopes backwards to compute skip distances for if/else-if/else patch behavior. `dump_scope()` then recursively emits head and tail patches through `emit_patch()`.

`output_code()` writes a generated C fragment containing `seqprog[]`, patch function typedefs, static patch functions generated from conditional expressions, the patch table, critical section table, and `NUM_CRITICAL_SECTIONS`. `back_patch()` resolves branch instructions whose labels were forward references. `output_listing()` can ask the user for conditional function truth values and uses `check_patch()` to suppress instructions from inactive patches.

## Dependencies

The file depends on the generated parser (`yyparse()`), generated scanner globals, symbol-table APIs from `aicasm_symbol.h`, queue macros, instruction formats from `aicasm_insformat.h`, and standard C/POSIX functions for files, options, memory, and process exit. It also calls `include_file()` and macro expansion APIs implemented in scanner/symbol support files outside this work item.

## Integration Points

The grammar file calls `seq_alloc()`, `cs_alloc()`, `scope_alloc()`, and `process_scope()` while parsing. The Makefile builds this file with generated lex/yacc sources into the `aicasm` executable. Generated C output is consumed by the driver build as sequencer firmware data and patch tables.

## Risks

Most state is global and assumes a single assembler invocation per process. Error handling goes through `stop()`, which closes and removes partial outputs when an error code is nonzero. The listing mode is interactive when conditional patches exist, which can block automated callers unless stdin supplies answers. Patch skip accounting in `process_scope()` is sensitive to nested if/else structure. `back_patch()` assumes unresolved labels ultimately become `LABEL` symbols and can report undefined labels late.

## Test/Build Signals

Build signals include successful linking with generated parsers, scanners, symbol code, and DB library. Functional signals include correct instruction count reporting, generated `seqprog[]` bytes matching source instructions, patch tables for conditionals, critical section ranges, symbol/register dumps when `-r` is used, no leftover output files after intentional parse errors, and listings that reflect selected patch conditions.
