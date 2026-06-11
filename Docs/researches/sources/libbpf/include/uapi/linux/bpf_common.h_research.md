# Research: sources/libbpf/include/uapi/linux/bpf_common.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/bpf_common.h`
Purpose: minimal classic-BPF/eBPF opcode taxonomy shared as UAPI. It defines bit-extraction macros (`BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`) plus opcode constants for load/store, ALU, and jump classes.

Important symbols/configuration: `BPF_LD`..`BPF_MISC`, size selectors `BPF_W/H/B`, addressing modes `BPF_IMM/ABS/IND/MEM/LEN/MSH`, ALU/jump ops like `BPF_ADD`, `BPF_JEQ`, and source selectors `BPF_K/BPF_X`. `BPF_MAXINSNS` defaults to `4096` unless already defined by the includer.

Dependencies/integration: standalone header with no includes; intended to be consumed by user space and kernel-facing tooling that encodes/decodes BPF instructions.

Risks/study notes: this file exposes classic encoding bitfields only; comment notes `BPF_DW` exists for eBPF but is not defined here. Consumers must treat these constants as ABI-stable wire encoding, not convenience enums.
