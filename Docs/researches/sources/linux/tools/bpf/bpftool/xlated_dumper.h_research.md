# Research: sources/linux/tools/bpf/bpftool/xlated_dumper.h

## Purpose
`xlated_dumper.h` declares the data model and public functions for bpftool's translated BPF instruction dumper.

## Important APIs/Data Structures
`struct kernel_sym` stores a kernel symbol address, name, and optional module. `struct dump_data` carries call base addresses, symbol mappings, JIT symbol arrays, BTF state, function info, line info, and a scratch buffer. The public API includes symbol load/search/destroy and three dump formats: JSON, plain, and graph.

## Control Flow
The header has no executable flow. Callers initialize `dump_data`, optionally load kernel symbols, invoke a dump function over an instruction buffer, and then destroy symbol storage.

## Dependencies
The header forward-declares `struct bpf_prog_linfo` and uses libbpf/BPF integer types that must be available in including files. Implementation depends on `xlated_dumper.c`.

## Integration Points
`prog.c` includes this header to dump translated or JITed program instructions without embedding disassembly logic in the command parser.

## Risks
`dump_data` is a cross-module contract. Field changes must be coordinated with both the caller and implementation. Scratch buffer size limits affect symbol and immediate formatting.

## Test/Build Signals
Compile failures reveal contract drift. Runtime validation is through `bpftool prog dump xlated` output modes.
