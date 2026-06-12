# Research: sources/linux/include/uapi/linux/bpf_perf_event.h

## Purpose
This header exposes the context structure passed to BPF programs attached to perf events. It gives user space and BPF toolchains the ABI layout for accessing sampled register state, sample period, and sampled address.

## Important APIs/data structures
`struct bpf_perf_event_data` contains `bpf_user_pt_regs_t regs`, `__u64 sample_period`, and `__u64 addr`. The register type is architecture-specific and comes from `asm/bpf_perf_event.h`.

## Control flow
There is no executable control flow. The kernel populates this structure when invoking a BPF perf-event program; BPF programs and loaders interpret fields by fixed offsets.

## Dependencies
The direct dependency is `asm/bpf_perf_event.h`, which supplies the architecture register ABI and integer types needed by this header.

## Integration points
Perf event BPF program types, libbpf skeletons, CO-RE metadata, and JIT/verifier logic depend on this layout. The header is part of the bridge between perf sampling and BPF program execution.

## Risks
Architecture variation in `bpf_user_pt_regs_t` is the main risk; user-space assumptions about register layout must match the target architecture. The structure is UAPI, so field order and widths are ABI-sensitive.

## Test/build signals
Compile tests should include this header on supported architectures. Runtime signals come from perf-event BPF selftests that read registers, sample period, and address fields and compare them with expected perf samples.
