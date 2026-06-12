# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.h

## Purpose
This header defines the symbol, expression, macro, scope, and critical-section data model used by the aic7xxx sequencer assembler. It is the shared contract between the scanner, parser, symbol-table implementation, and output-generation code.

## Important APIs/data structures
`symtype` classifies symbols as registers, aliases, SCB/SRAM locations, enum entries, fields, masks, constants, labels, conditionals, or macros. `struct symbol` stores a name, type, reference count, type-specific union payload, and debug-generation flag. Important payload structures include `reg_info` for address/size/access/modes/fields, `field_info` for value/mask/referenced registers, `const_info`, `alias_info`, `label_info`, `cond_info`, and `macro_info` with a `STAILQ` of compiled regex arguments. The header also defines `expression_t`, `symbol_ref_t`, `critical_section_t`, `scope_t`, `patch_info_t`, `symlist_t`, and queue-head aliases for scope and critical-section tracking.

## Control flow
This header has no executable control flow, but it shapes parser and code-generation state transitions. Symbols begin as `UNINITIALIZED`, are assigned a concrete `symtype` by grammar actions, gather references in `symlist_t` structures, and are eventually dumped or freed by `aicasm_symbol.c`. Scope objects track conditional nesting, patch addresses, and generated skip-instruction bookkeeping across parser actions.

## Dependencies
The header depends directly on `../queue.h` for `SLIST`, `STAILQ`, and `TAILQ` declarations and on POSIX `regex_t` being visible to users that compile macro support. Its fixed-width fields assume standard kernel/userland integer typedefs such as `u_int` and `uint8_t` are available before inclusion.

## Integration points
`aicasm_scan.l` uses `symbol_t`, `macro_arg`, and macro queues while lexing and expanding macros. `aicasm_symbol.c` allocates, frees, sorts, merges, and dumps these structures. Parser code from `aicasm_gram.y` is expected to populate `reg_info`, `field_info`, scope stacks, conditional patch data, and macro metadata according to this contract.

## Risks
There are no include guards in this header, so repeated inclusion relies on translation-unit discipline. Many structures contain raw pointers and intrusive queue links, so ownership and initialization must be exact; uninitialized list heads or missing union payloads can crash list traversal and cleanup. Several integer fields are narrow (`uint8_t` masks, modes, values), which matches hardware definitions but can silently truncate if parser validation is incomplete. Macro argument regex objects require explicit `regfree()` elsewhere if they are compiled dynamically; this header only describes storage.

## Test/build signals
Build signals are successful compilation of scanner, parser, and symbol table with no structure mismatch warnings. Behavioral tests should exercise every `symtype` payload through parse, dump, and delete paths; condition/scope nesting with else branches; macro definitions with argument regex entries; and list initialization for `symlist_t`, `scope_list`, and `scope_tailq`.
