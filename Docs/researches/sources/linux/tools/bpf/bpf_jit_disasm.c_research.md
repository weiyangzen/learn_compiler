# Research: sources/linux/tools/bpf/bpf_jit_disasm.c

## Purpose
This program extracts the last BPF JIT image dump from the kernel log or a file and disassembles the native machine code with binutils. It is used to inspect JIT compiler output for debugging and verification.

## Important APIs/Data Structures
Important helpers are `get_log_buff()`, `get_last_jit_image()`, and `get_asm_insns()`. `get_last_jit_image()` uses a regex matching `flen=... proglen=... pass=... image=...` and then parses following `JIT code` hex lines into a byte buffer. `get_asm_insns()` configures `disassemble_info` and a binutils disassembler for the current executable architecture.

## Control Flow
`main()` parses `-o`, `-f <file>`, and `-O <file>`, initializes BFD, reads the log buffer, extracts the last image, and either disassembles to stdout or writes the raw image to a file. With `-o`, bytes are printed alongside disassembly.

## Dependencies
It depends on `libbfd`, `libopcodes`, binutils disassembler APIs, regex, `/proc/<pid>/exe`, and either `klogctl()` access or an input file. Build feature macros handle binutils disassembler signature changes.

## Integration Points
The top-level BPF Makefile builds it with `-lopcodes -lbfd -ldl`. The tool expects kernel BPF JIT logging enabled through `/proc/sys/net/core/bpf_jit_enable` and consumes the kernel's text dump format.

## Risks
Kernel log access may require privileges or be disabled. The parser assumes a specific log format and asserts that parsed bytes match `proglen`. The disassembler architecture is inferred from the tool executable, so cross-architecture dumps may not disassemble correctly. Very large `proglen` values are capped at 1,000,000 bytes.

## Test/Build Signals
Build success depends on compatible binutils libraries. Runtime smoke tests include `-f` against a saved JIT log, `-o` output with opcode bytes, `-O` producing a binary file of expected length, and graceful "No JIT image found" behavior for unrelated logs.
