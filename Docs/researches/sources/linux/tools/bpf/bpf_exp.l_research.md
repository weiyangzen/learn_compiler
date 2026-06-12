# Research: sources/linux/tools/bpf/bpf_exp.l

## Purpose
This flex lexer tokenizes the classic BPF assembler language used by `bpf_asm`. It recognizes mnemonics, packet extensions, registers, punctuation, labels, numeric literals, and comments.

## Important APIs/Data Structures
The lexer returns tokens declared by `bpf_exp.y`, including `OP_LDB`, `OP_JEQ`, `OP_RET`, `K_PKT_LEN`, `extension`, `number`, and `label`. It fills `yylval.number` for numbers and BPF extension IDs, and `yylval.label` for identifier labels.

## Control Flow
Rules match instruction mnemonics first, then extension names such as `proto`, `ifidx`, `vlan_tci`, and `rand`, then punctuation/register tokens, then hexadecimal, binary, decimal, and octal numbers, then labels. C-style comments, semicolon comments, line-leading `#` comments, whitespace, and newlines are ignored. Unknown characters call `yyerror()`.

## Dependencies
It depends on flex, `linux/filter.h` for `SKF_AD_*` constants, and the generated bison header `bpf_exp.yacc.h`. It uses case-insensitive lexing through `%option caseless`.

## Integration Points
The top-level BPF Makefile generates `bpf_exp.lex.c`, which links with the bison parser and `bpf_asm.c`. Tokens feed grammar actions that emit `struct sock_filter` instructions.

## Risks
The lexer allocates label strings with `strdup()` and relies on parser cleanup. Extension names map to kernel classic BPF ancillary data offsets; adding new extensions requires keeping lexer and kernel headers aligned. Because it is case-insensitive, labels that differ only by case are not distinct at lexing time.

## Test/Build Signals
Flex generation and compilation are build signals. Runtime tests should cover each numeric base, label parsing, comments, extension names, `%x` register syntax, and unknown-character error reporting with line numbers.
