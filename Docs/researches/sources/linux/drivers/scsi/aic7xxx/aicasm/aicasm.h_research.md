# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm.h

## Purpose

This header provides shared declarations for the `aicasm` assembler implementation. It defines include-path metadata, include-source types, global parser/assembler state, and function prototypes used across the main program, grammar, scanners, and symbol support code.

## Important APIs/Data Structures

`path_entry_t` stores an include directory and whether it applies only to quoted includes. `include_type` distinguishes quoted includes, bracketed includes, and the primary source file. `SLIST_HEAD(path_list, path_entry)` defines the include search path container.

The header declares shared globals such as `search_path`, `cs_tailq`, `scope_stack`, `patch_functions`, `includes_search_curdir`, `appname`, `stock_include_file`, `yylineno`, `yyfilename`, `prefix`, `patch_arg_list`, `versions`, `src_mode`, and `dst_mode`.

The shared function prototypes are `stop()`, `include_file()`, `expand_macro()`, `seq_alloc()`, `cs_alloc()`, `scope_alloc()`, and `process_scope()`.

## Control Flow

The header does not define runtime control flow, but it wires together the assembler phases. Scanners call `include_file()` and `expand_macro()` while producing tokens. Grammar actions call allocation and scope-processing functions. Any component can call `stop()` for fatal diagnostics and cleanup. The source and destination mode globals are updated by grammar directives and consulted during instruction type checking.

## Dependencies

The only direct include is `../queue.h`, which supplies BSD-style singly-linked, singly-tail, and tail queue macros used throughout the assembler. The forward declaration of `struct symbol` avoids including the full symbol header here.

## Integration Points

`aicasm.c`, `aicasm_gram.y`, `aicasm_macro_gram.y`, `aicasm_macro_scan.l`, and related scanner/symbol sources include this header. It is the contract between generated and handwritten pieces of the host assembler.

## Risks

Because this header exposes mutable global state, parser and scanner components are tightly coupled. Include-path behavior depends on `includes_search_curdir` and the `quoted_includes_only` flag being updated exactly as command-line parsing expects. `stop()` is declared `noreturn`, so callers rely on it for cleanup and process termination after errors.

## Test/Build Signals

Build signals include generated parser and scanner sources compiling with these declarations. Functional signals include correct include search behavior for `-I`, `-I-`, quoted includes, bracketed includes, accurate source filename/line diagnostics, and correct mode tracking across parsed directives.
