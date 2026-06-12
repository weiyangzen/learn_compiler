# Research: sources/linux/arch/loongarch/include/uapi/asm/bpf_perf_event.h

## Purpose
Exposes the LoongArch perf-event register context contract visible to BPF/perf user tooling.

## Important APIs/Data Structures
Key types: `user_pt_regs`. Notable macros/constants: `_UAPI__ASM_BPF_PERF_EVENT_H__`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
Direct dependencies visible in this file include `linux/ptrace.h`.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
