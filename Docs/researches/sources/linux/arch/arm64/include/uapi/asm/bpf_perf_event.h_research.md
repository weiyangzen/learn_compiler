# Research: sources/linux/arch/arm64/include/uapi/asm/bpf_perf_event.h

## Purpose
- Connects BPF perf event register capture code to the ARM64 user register structure.

## Important APIs/data structures
- Includes `asm/ptrace.h` and aliases `bpf_user_pt_regs_t` to `struct user_pt_regs`.

## Control flow
- Compile-time only; BPF UAPI users include this header to learn the register-set type for ARM64 perf samples.

## Dependencies
- Depends on the UAPI ptrace register layout.

## Integration points
- Used by eBPF tooling and perf interfaces that need a stable type name for user register snapshots.

## Risks
- Any incompatible change to `struct user_pt_regs` propagates into BPF consumer expectations through this alias.

## Test/build signals
- Primarily validated by BPF and perf userspace builds.
