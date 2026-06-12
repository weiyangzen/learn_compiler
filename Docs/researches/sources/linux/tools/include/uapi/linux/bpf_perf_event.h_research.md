# Research: sources/linux/tools/include/uapi/linux/bpf_perf_event.h

## Purpose

`bpf_perf_event.h` defines the userspace-visible context structure used when BPF programs run from perf event hooks. It connects architecture register state with perf sampling metadata.

## Important APIs and Data Structures

The sole data structure is `struct bpf_perf_event_data`. It contains `bpf_user_pt_regs_t regs`, `__u64 sample_period`, and `__u64 addr`. The register type comes from the architecture-specific include and is the central field for BPF programs that inspect interrupted userspace state.

## Control Flow

There is no executable flow in the header. The ABI flow is producer/consumer: kernel perf event execution populates the struct, then BPF helpers and programs interpret its fields as their context.

## Dependencies

The file includes `<asm/bpf_perf_event.h>`, which supplies `bpf_user_pt_regs_t` and any architecture-specific register layout. It also relies indirectly on Linux integer typedefs made available by that architecture header.

## Integration Points

This header integrates BPF tracing/perf event program types with perf sampling. User tooling that compiles BPF programs or generates context bindings needs the exact field order and architecture register definition.

## Risks

The most important risk is architecture variance: `regs` is not defined in this file, so portable tools must defer to the target architecture. Consumers must also treat `addr` and `sample_period` as event metadata, not as universally meaningful values for every perf event.

## Test and Build Signals

Signals include BPF perf-event programs compiling against this header, architecture headers providing `bpf_user_pt_regs_t`, and runtime tests confirming sample period and address fields match perf events observed by userspace.
