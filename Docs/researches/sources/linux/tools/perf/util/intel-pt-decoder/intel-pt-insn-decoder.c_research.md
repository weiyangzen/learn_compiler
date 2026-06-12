# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.c

## Purpose
`intel-pt-insn-decoder.c` wraps the x86 instruction decoder and maps decoded opcodes to Intel PT branch semantics and perf sample flags. It is used by trace decoders to classify branch source instructions and format debug descriptions.

## Important APIs/Data Structures
The core internal function is `intel_pt_insn_decoder()`, which fills `struct intel_pt_insn` from a decoded `struct insn`. Exported functions include `intel_pt_get_insn()`, `arch_is_uncond_branch()`, `dump_insn()`, `intel_pt_insn_name()`, `intel_pt_insn_desc()`, and `intel_pt_insn_type()`. `branch_name[]` maps operation enums to display names.

## Control Flow
`intel_pt_get_insn()` calls `insn_decode()` in 64-bit or 32-bit mode, rejects decode failures or lengths beyond the supplied buffer, classifies the instruction, and copies raw instruction bytes into the bounded Intel PT buffer. Classification switches on opcode bytes and selected ModRM/prefix fields to identify calls, returns, conditional branches, jumps, loops, interrupts, syscalls, sysrets, VM entry, and ERET variants. Relative displacements are extracted for conditional and unconditional direct branches with endian handling.

## Dependencies
The file depends on `arch/x86/include/asm/insn.h`, Linux kernel helpers, endian/byteswap support, perf `event.h`, `dump-insn.h`, `util/sample.h`, and `intel-pt-insn-decoder.h`. It assumes x86 instruction encoding and `PERF_IP_FLAG_*` values.

## Integration Points
Intel BTS uses `intel_pt_get_insn()` and `intel_pt_insn_type()` to synthesize branch samples. Intel PT decode and logging use instruction names and descriptions. `arch_is_uncond_branch()` and `dump_insn()` are generic architecture hooks expected by other perf disassembly paths.

## Risks
Opcode classification must track x86 ISA additions; missed instructions can produce incorrect branch flags or trace mismatch behavior. Buffer-size assertions protect against x86 maximum instruction length changes. The `dump_insn()` string assembly is compact and should be reviewed carefully if formatting changes because buffer accounting is manual.

## Test/Build Signals
Builds should cover x86 decoder headers and endian variants. Unit tests should decode direct/indirect calls, returns, far branches, conditional branches, loops, syscall/sysret, sysenter/sysexit, VM entry, ERET encodings, REX2 `jmpabs`, AVX/XOP non-branch handling, invalid bytes, and truncated buffers.
