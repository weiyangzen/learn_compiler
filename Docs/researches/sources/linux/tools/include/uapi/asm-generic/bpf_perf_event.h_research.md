# Research: sources/linux/tools/include/uapi/asm-generic/bpf_perf_event.h

## Purpose

`asm-generic/bpf_perf_event.h` supplies the generic BPF perf-event register type alias.

## Important APIs and Data Structures

The key typedef is `bpf_user_pt_regs_t`, defined as `struct pt_regs`.

## Control Flow

There is no runtime behavior; the file only declares a type alias.

## Dependencies

The header includes `<linux/ptrace.h>` for `struct pt_regs`.

## Integration Points

Architecture forwarding headers include this generic version when no arch-specific BPF perf-event register layout is needed.

## Risks

The alias is only correct when generic `struct pt_regs` is suitable for BPF user register access. Architectures with special register layouts should provide their own header.

## Test and Build Signals

Signals include BPF tool builds that include the generic header and compile-time type availability for `bpf_user_pt_regs_t`.
