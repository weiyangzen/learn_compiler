# Research: sources/linux/tools/bpf/bpf_asm.c

## Purpose
This file is the small command-line frontend for the classic BPF assembler. It opens an input program, handles the `-c` C-style output option, and delegates actual parsing/emission to the generated parser implementation.

## Important APIs/Data Structures
The key external API is `bpf_asm_compile(FILE *fp, bool cstyle)`, implemented from `bpf_exp.y`. Local state is limited to `FILE *fp`, `bool cstyle`, and argument iteration.

## Control Flow
`main()` defaults input to `stdin`. It scans arguments; any argument beginning with `-c` enables C-style output. The first successfully opened non-option file becomes input, and failure to open a path falls back to stdin and continues scanning. Finally it calls `bpf_asm_compile(fp, cstyle)` and returns success.

## Dependencies
It depends on libc file I/O and the generated assembler parser/lexer linked into `bpf_asm`. The supported language is defined by `bpf_exp.l` and `bpf_exp.y`.

## Integration Points
The top-level BPF Makefile links this object with `bpf_exp.yacc.o` and `bpf_exp.lex.o`. Its output can be consumed by kernel socket filter APIs, `bpf_dbg`, or other tools expecting classic BPF decimal instruction blobs.

## Risks
Argument handling is minimal. Unknown options are treated as filenames unless they start with `-c`. Failure to open a requested file silently falls back to stdin, which can hide user mistakes. Parser errors exit from `yyerror()`, not from this wrapper.

## Test/Build Signals
Compilation and linking into `bpf_asm` are the build signals. Runtime smoke tests should verify stdin input, file input, default decimal blob output, and `-c` C initializer output.
