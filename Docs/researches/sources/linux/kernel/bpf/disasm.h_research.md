# Research: sources/linux/kernel/bpf/disasm.h

## Purpose

This header declares the BPF disassembler interface shared by kernel and non-kernel build contexts. It defines the callback contract used to print BPF instructions and exposes helper/string lookup functions implemented in `disasm.c`.

## Important APIs/data structures

- `bpf_alu_string[16]` and `bpf_class_string[8]` are extern opcode string tables.
- `func_id_name(int id)` resolves a BPF helper ID to a printable name.
- `bpf_insn_print_t` is the printf-style output callback.
- `bpf_insn_revmap_call_t` lets callers map call instructions to custom names.
- `bpf_insn_print_imm_t` lets callers map full immediates to custom text.
- `struct bpf_insn_cbs` groups print, call-name, immediate-name, and private data callbacks.
- `print_bpf_insn()` is the primary disassembly API.

## Control flow

This file has no executable control flow. It gates includes for kernel versus non-kernel contexts, declares callback types, and publishes the `print_bpf_insn()` prototype. Runtime behavior is implemented by `disasm.c`.

## Dependencies

The header depends on `linux/bpf.h` for `struct bpf_insn`, `linux/kernel.h` for annotations such as `__printf`, and `linux/stringify.h`. Outside the kernel, it includes standard `stdio.h` and `string.h`.

## Integration points

Any component that wants instruction text includes this header, fills `struct bpf_insn_cbs`, and calls `print_bpf_insn()`. The callback design lets verifier logs, debug dumps, and tooling supply their own output sink and symbolization policy while reusing the common instruction formatter.

## Risks

Because callbacks are raw function pointers, callers must provide a valid `cb_print` and compatible `private_data`. The header is part of a shared contract with `disasm.c`; changes to callback signatures or exported tables require all callers to be updated together.

## Test/build signals

Build coverage should include both kernel compilation and any non-kernel users that rely on the alternate includes. Compile-time type checking from the `__printf` annotation helps catch printer argument mismatches. Functional test signals come from `disasm.c` callers successfully formatting instructions through this interface.
