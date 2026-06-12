# Research: sources/linux/tools/include/uapi/asm/bpf_perf_event.h

## Purpose

`uapi/asm/bpf_perf_event.h` forwards BPF perf-event register definitions to architecture-specific headers when available.

## Important APIs and Data Structures

The key exported type is `bpf_user_pt_regs_t`, supplied by the selected architecture header or by the generic fallback.

## Control Flow

Preprocessor branches include arm64, arc, s390, riscv, or loongarch BPF perf-event UAPI headers for matching targets. Other targets include `<uapi/asm-generic/bpf_perf_event.h>`.

## Dependencies

The header depends on architecture UAPI paths and the generic BPF perf-event header.

## Integration Points

BPF and perf tooling include this path to get the correct user register type for the target architecture.

## Risks

Wrong architecture selection gives BPF programs or tooling an incorrect register layout. New architectures need explicit forwarding when generic `pt_regs` is insufficient.

## Test and Build Signals

Signals include BPF selftest/tool builds on forwarded architectures, generic fallback compile tests, and type layout checks where architecture register structures are inspected.
