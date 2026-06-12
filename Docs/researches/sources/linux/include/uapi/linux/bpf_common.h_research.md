# Research: sources/linux/include/uapi/linux/bpf_common.h

## Purpose
This UAPI header defines the shared classic BPF instruction encoding constants used by user space and kernel-facing filter tooling. It describes how to decode an instruction opcode into class, size, addressing mode, ALU/jump operation, and source selector.

## Important APIs/data structures
The public API is macro-only. `BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, and `BPF_SRC` mask opcode fields, while constants such as `BPF_LD`, `BPF_JMP`, `BPF_W`, `BPF_ABS`, `BPF_ADD`, `BPF_JEQ`, `BPF_K`, and `BPF_X` define legal field values. `BPF_MAXINSNS` defaults to 4096 unless a prior definition overrides it.

## Control flow
There is no runtime control flow. Consumers combine and mask opcode bits when assembling, validating, disassembling, or interpreting BPF instructions.

## Dependencies
The file has no includes and depends only on C preprocessor support. It is commonly paired with BPF instruction structures from other Linux UAPI headers.

## Integration points
Packet filter loaders, socket filter users, seccomp-related tooling, and BPF disassemblers rely on these numeric constants matching kernel opcode decoding. The `BPF_MAXINSNS` guard lets other headers or build contexts set a different limit before inclusion.

## Risks
The values are ABI constants and cannot be renumbered. Confusing classic BPF with eBPF can be risky because `BPF_DW` is only mentioned in a comment here, not defined. The macro names are generic and may collide with non-Linux BPF definitions if included into broad namespaces.

## Test/build signals
Build coverage comes from compiling UAPI consumers that include this header and from kernel/user-space BPF selftests that assemble and load filters. Useful checks include verifying opcode masks against known instruction encodings and ensuring `BPF_MAXINSNS` remains stable where expected.
