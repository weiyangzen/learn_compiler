# Research: sources/linux/scripts/genksyms/Makefile

## Purpose
This Kbuild makefile declares the `genksyms` host tool and its generated parser/lexer object composition. `genksyms` computes module symbol version hashes from parsed C declarations.

## Important APIs/Data Structures
The key build variables are `hostprogs-always-y += genksyms`, `genksyms-objs := genksyms.o parse.tab.o lex.lex.o`, and per-object `HOSTCFLAGS_*` entries for generated yacc/flex outputs.

## Control Flow
Kbuild sees `hostprogs-always-y` and always builds the host executable when this directory is visited. It compiles the main implementation, Bison-generated parser object, and Flex-generated lexer object into one tool. The explicit dependency `$(obj)/lex.lex.o: $(obj)/parse.tab.h` ensures the lexer can include parser token definitions before compilation.

## Dependencies
It depends on the kernel hostprogs infrastructure, the local `genksyms.c`, `parse.y`, `lex.l`, and generated `parse.tab.h`. Include search is pointed at `$(src)` because generated C sources include headers from the source directory.

## Integration Points
The resulting `scripts/genksyms/genksyms` binary is used by module build rules for symbol CRC generation and version dump/reference flows.

## Risks
Missing parser-header ordering breaks lexer compilation. Host compiler include paths must resolve local headers and shared script include headers. Any object list mismatch can silently omit parser, lexer, or hashing behavior.

## Test/Build Signals
Signals are successful host build of `genksyms`, regenerated parser/lexer outputs compiling cleanly, and module builds producing `#SYMVER` records without parser token errors.
