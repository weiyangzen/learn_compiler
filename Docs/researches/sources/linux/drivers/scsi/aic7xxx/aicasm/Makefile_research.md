# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/Makefile

## Purpose

This Makefile builds `aicasm`, the userland assembler used to generate sequencer firmware artifacts for the AIC7xxx driver. It is deliberately separate from normal kernel CFLAGS because the program is a host tool, not kernel code.

## Important APIs/Data Structures

The main variables are `PROG`, `OUTDIR`, `CSRCS`, `YSRCS`, `LSRCS`, `GENHDRS`, `GENSRCS`, `SRCS`, `LIBS`, `AICASM_CFLAGS`, `LEX`, `YACC`, and `YFLAGS`. The generated headers and sources include parser outputs from `aicasm_gram.y` and `aicasm_macro_gram.y`, lexer outputs from `aicasm_scan.l` and `aicasm_macro_scan.l`, and generated `aicdb.h` for Berkeley DB 1.85 compatibility include selection.

## Control Flow

The default `$(PROG)` target creates `OUTDIR`, generates headers, generates parser and scanner sources, then compiles the host program with `$(AICASM_CC)` and links against `-ldb`. `HOSTCC` is preferred when provided, otherwise `CC` is used.

Bison rules generate `$(OUTDIR)/aicasm_gram.c`, `$(OUTDIR)/aicasm_gram.h`, `$(OUTDIR)/aicasm_macro_gram.c`, and `$(OUTDIR)/aicasm_macro_gram.h`. Flex rules generate `$(OUTDIR)/aicasm_scan.c` and `$(OUTDIR)/aicasm_macro_scan.c`; the macro scanner uses the `mm` prefix to avoid symbol collisions. The `aicdb.h` rule probes several distro-specific paths for `db_185.h` and emits an include line for the first match.

## Dependencies

The build requires a host C compiler, `flex`, `bison`, Berkeley DB development headers/library compatible with the 1.85 API, and the local assembler sources. Debug builds add parser and scanner tracing flags plus `-DDEBUG -g`.

## Integration Points

The kernel build can invoke this Makefile as a host-tool build step. Generated parser/scanner files are written under `OUTDIR`, allowing out-of-tree generation. `aicdb.h` bridges source code that expects DB 1.85 names to system-specific include locations.

## Risks

The `aicdb.h` rule prints an install message if no DB header is found but does not fail explicitly in the shown recipe, which can defer failure to compilation. The Makefile assumes the selected DB header matches `-ldb`. Generated files depend on exact flex/bison behavior and prefixes, especially for the `mm` macro parser namespace. `clean-files` uses generated paths and should be checked when `OUTDIR` is not the default.

## Test/Build Signals

Signals include successful generation of all parser/scanner files, successful creation of `aicdb.h`, and a linked `$(OUTDIR)/aicasm` executable. A debug build should produce bison `.output` files and scanner/parser tracing support. A clean target should remove generated sources, generated headers, outputs, and the executable.
