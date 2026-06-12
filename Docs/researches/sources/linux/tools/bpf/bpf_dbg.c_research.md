# Research: sources/linux/tools/bpf/bpf_dbg.c

## Purpose
This file implements an interactive debugger and emulator for classic BPF programs over packets from a pcap file. It lets users load filters, load pcaps, run programs, single-step, inspect disassembly, dump raw instructions, and manage breakpoints.

## Important APIs/Data Structures
Important structures are `shell_cmd`, pcap file/header structs, and `bpf_regs` with `A`, `X`, scratch memory `M`, return state, and program counter. Global state includes `bpf_image`, `bpf_prog_len`, breakpoint slots, register history, pcap mapping pointers, and packet position. `op_table` maps classic BPF opcodes to textual mnemonics.

## Control Flow
The shell command table dispatches `load`, `select`, `step`, `run`, `breakpoint`, `disassemble`, `dump`, and `quit`. `cmd_load_bpf()` parses comma-separated instruction blobs and validates them with `SO_ATTACH_FILTER`. `try_load_pcap()` memory-maps a tcpdump-format pcap. `bpf_run_all()` and `bpf_run_stepping()` repeatedly call `bpf_single_step()`, stop at breakpoints or requested step counts, and advance packets when a return is reached.

## Dependencies
It depends on Linux classic BPF definitions, sockets, pcap file layout, mmap, readline/history, and network byte-order helpers. It uses a real kernel socket attach to validate the loaded BPF program, but execution itself is userspace emulation and does not support BPF extensions.

## Integration Points
Input programs can come from `bpf_asm` output or `tcpdump -ddd`-style output. The debugger is built by `tools/bpf/Makefile` and complements the assembler and JIT disassembler for classic BPF development and verification.

## Risks
The emulator intentionally lacks extension support and rejects programs using `SKF_AD_OFF` extensions after kernel validation. Pcap parsing only accepts one magic value and does not handle all pcap variants or endianness forms. Register history is bounded by `BPF_MAXINSNS + 1`; very unusual stepping paths could exhaust assumptions. Some error paths after open/mmap do not fully unwind immediately.

## Test/Build Signals
Build requires readline. Runtime signals include loading a valid BPF blob, loading a simple pcap, `disassemble` matching expected labels, `run` producing pass/fail counts, `step` showing register/packet dumps, and breakpoint reset/set behavior working.
