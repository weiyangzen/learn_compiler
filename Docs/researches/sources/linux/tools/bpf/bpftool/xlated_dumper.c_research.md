# Research: sources/linux/tools/bpf/bpftool/xlated_dumper.c

## Purpose
`xlated_dumper.c` formats BPF translated instruction streams for bpftool in plain, JSON, and graph label formats. It enriches instructions with kernel symbols, BTF function prototypes, line info, opcodes, and map/subprogram references.

## Important APIs/Data Structures
It operates on `struct dump_data` from `xlated_dumper.h`. Public functions are `kernel_syms_load()`, `kernel_syms_destroy()`, `kernel_syms_search()`, `dump_xlated_json()`, `dump_xlated_plain()`, and `dump_xlated_for_graph()`. It uses libbpf disassembler callbacks for printing instructions, calls, and immediates.

## Control Flow
Symbol loading reads `/proc/kallsyms`, records non-zero symbols, captures `__bpf_call_base`, and sorts by address. Dump functions walk `struct bpf_insn` arrays, skip the second half of double-wide immediates, optionally emit BTF function and line info, call `print_bpf_insn()`, and optionally append opcode bytes. Graph mode escapes label-sensitive characters and line breaks.

## Dependencies
The file depends on libbpf internal disassembly helpers, bpftool BTF dump helpers, JSON writer APIs, `/proc/kallsyms`, and Linux BPF instruction definitions.

## Integration Points
`prog.c` prepares instruction buffers and `dump_data`, then calls this module for `bpftool prog dump xlated` and graph output.

## Risks
Kernel symbol visibility may be blocked by `kptr_restrict`, producing less helpful call names. Address arithmetic for helper and pseudo-call symbols depends on accurate JIT symbol arrays. JSON format must preserve valid object/array boundaries while disassembly text is generated through callbacks.

## Test/Build Signals
Build is tied to bpftool and libbpf disassembler internals. Runtime tests should cover interpreted and JITed programs, `opcodes`, BTF line info, JSON output, and graph output.
