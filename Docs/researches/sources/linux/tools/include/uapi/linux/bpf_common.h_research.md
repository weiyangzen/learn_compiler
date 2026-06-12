# Research: sources/linux/tools/include/uapi/linux/bpf_common.h

## Purpose

`bpf_common.h` defines the shared classic BPF instruction encoding constants used by userspace-facing BPF filter programs. It is a compact UAPI header for decoding the `code` field into instruction class, size, addressing mode, operation, and source selector.

## Important APIs and Data Structures

There are no structs. The important APIs are macro decoders such as `BPF_CLASS(code)`, `BPF_SIZE(code)`, `BPF_MODE(code)`, `BPF_OP(code)`, and `BPF_SRC(code)`. Constants include instruction classes (`BPF_LD`, `BPF_LDX`, `BPF_ST`, `BPF_ALU`, `BPF_JMP`, `BPF_RET`, `BPF_MISC`), operand sizes (`BPF_W`, `BPF_H`, `BPF_B`), modes (`BPF_IMM`, `BPF_ABS`, `BPF_IND`, `BPF_MEM`, `BPF_LEN`, `BPF_MSH`), ALU/JMP operations, and the `BPF_K`/`BPF_X` source selector.

## Control Flow

This header has no runtime control flow. Consumers combine and mask bitfields in instruction opcodes, then switch on the macro results when validating, interpreting, compiling, or formatting BPF instructions.

## Dependencies

The file is self-contained and depends only on the C preprocessor. It intentionally does not include Linux type headers because it exports constants, not typed objects.

## Integration Points

`filter.h` includes this header and builds socket-filter structs around these opcode encodings. Tooling that parses classic BPF bytecode must preserve the bit layout here to stay ABI-compatible with kernel filter attachment APIs.

## Risks

The macros assume callers pass an opcode-sized integer. Misclassifying bits can turn a filter into a different load, jump, or return operation. `BPF_MAXINSNS` is conditionally defined, so consumers that predefine it can change verifier or tooling limits.

## Test and Build Signals

Signals are successful compilation of socket filter users, correct decode/encode round trips for every class/mode/op combination, and filter programs accepted by attach paths that include `linux/filter.h`.
