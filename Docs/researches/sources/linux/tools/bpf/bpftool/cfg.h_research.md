# Research: sources/linux/tools/bpf/bpftool/cfg.h

## Purpose
This header exposes bpftool's translated-program CFG dump function. It is the narrow public interface for `cfg.c`.

## Important APIs/Data Structures
The single exported declaration is `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum)`. It includes `xlated_dumper.h` for `struct dump_data`.

## Control Flow
There is no runtime control flow. The include guard `__BPF_TOOL_CFG_H` prevents multiple inclusion.

## Dependencies
It depends on `xlated_dumper.h` and on the including translation unit having `bool` available through included headers. The implementation depends on the buffer being translated eBPF instructions.

## Integration Points
Other bpftool source files include this header when they need DOT graph output for translated BPF programs. The implementation lives in `cfg.c`.

## Risks
The interface uses `void *buf` and byte length, so callers must pass correctly aligned and sized `struct bpf_insn` data. There is no compile-time type protection for the instruction buffer.

## Test/Build Signals
Successful compilation of any caller plus `cfg.c` is the build signal. Runtime validation belongs to `dump_xlated_cfg()` users and should confirm graph output is produced for known instruction buffers.
