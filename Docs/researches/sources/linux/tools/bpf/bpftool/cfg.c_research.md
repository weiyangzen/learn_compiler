# Research: sources/linux/tools/bpf/bpftool/cfg.c

## Purpose
This file builds and emits a DOT control-flow graph for translated eBPF instructions. It partitions programs into functions and basic blocks, adds control-flow edges, and renders graph nodes with translated instruction text.

## Important APIs/Data Structures
Core structures are `cfg`, `func_node`, `bb_node`, and `edge_node`. Edges carry `EDGE_FLAG_FALLTHROUGH` and `EDGE_FLAG_JUMP`. Fixed entry and exit blocks use indexes `ENTRY_BLOCK_INDEX` and `EXIT_BLOCK_INDEX`. The exported API is `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum)`.

## Control Flow
`dump_xlated_cfg()` initializes a CFG, calls `cfg_build()`, dumps DOT output, and destroys allocations. Build flow partitions functions at pseudo-call targets, partitions basic-block heads at jump targets and fallthroughs, computes block tails and indexes, inserts entry/exit dummy blocks, and adds fallthrough/jump edges based on each block's tail instruction. Dump flow prints DOT graph, subgraphs per function, block nodes, successor edges, and invisible layout edges.

## Dependencies
It depends on Linux list macros, BPF instruction encoding macros, bpftool error reporting, and `dump_xlated_for_graph()` from the translated-instruction dumper. Input must be a buffer of `struct bpf_insn` instructions.

## Integration Points
`cfg.h` exposes the graph dumper to other bpftool modules. It is used where bpftool supports graph output for translated programs, sharing formatting settings for opcodes and line numbers.

## Risks
The code assumes jump targets resolve to block heads found in the same function. Bad or verifier-invalid instruction streams could produce null destinations and crash while drawing edges. Function partitioning only recognizes `BPF_PSEUDO_CALL` local calls. Allocation failure aborts graph building with an error but may skip partially generated output.

## Test/Build Signals
Build signals are successful compilation with list and BPF macros. Functional tests should feed translated programs with straight-line code, conditional branches, unconditional jumps, exits, and local function calls, then validate DOT contains expected clusters, entry/exit nodes, labels, and edges.
