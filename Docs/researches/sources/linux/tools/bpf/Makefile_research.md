# Research: sources/linux/tools/bpf/Makefile

## Purpose
This Makefile builds the top-level BPF tools: `bpf_jit_disasm`, `bpf_dbg`, `bpf_asm`, and the nested `bpftool` and `resolve_btfids` targets. It also handles feature detection for disassembler compatibility.

## Important APIs/Data Structures
Important variables include `LEX`, `YACC`, `CFLAGS`, `FEATURE_TESTS`, `PROGS`, `srctree`, and `OUTPUT`. Pattern rules generate `.yacc.c` from `.y` with bison and `.lex.c` from `.l` with flex. Feature flags can define `DISASM_FOUR_ARGS_SIGNATURE` and `DISASM_INIT_STYLED`.

## Control Flow
The default `all` target builds the three local programs and descends into `bpftool`. `bpf_asm` depends on the generated lexer/parser objects. `bpf_jit_disasm` links with `-lopcodes -lbfd -ldl`, while `bpf_dbg` links with readline. `clean`, `install`, `bpftool_*`, and `resolve_btfids_*` delegate or remove generated files.

## Dependencies
The build depends on flex, bison, a C compiler, readline, binutils libraries, and Linux UAPI headers under `tools/include`. Feature detection depends on `tools/build/Makefile.feature` unless a feature dump is supplied.

## Integration Points
This is the entry point for `sources/linux/tools/bpf`. It compiles `bpf_exp.l` and `bpf_exp.y` into the assembler frontend, builds standalone classic BPF utilities, and descends into `bpftool` and `resolve_btfids`.

## Risks
Optional feature detection affects disassembler ABI handling; mismatched binutils headers/libraries can break `bpf_jit_disasm`. Clean targets skip feature detection, so stale feature artifacts can remain outside expected paths if `OUTPUT` changes. `srctree` inference assumes the Linux tools layout.

## Test/Build Signals
Healthy signals are successful builds of all three local binaries plus `bpftool`. For `bpf_asm`, generated `.yacc.*` and `.lex.*` files should compile cleanly. Runtime smoke tests include assembling a trivial filter, launching `bpf_dbg`, and disassembling a captured JIT dump file.
