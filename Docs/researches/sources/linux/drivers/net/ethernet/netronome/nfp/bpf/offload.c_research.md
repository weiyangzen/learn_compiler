# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/offload.c

## Purpose
This file implements the BPF offload device operations for NFP: program prepare/translate/destroy, offloaded map allocation and map ops, neutral-map pointer tracking, perf-event delivery, MTU checks, and loading/stopping JITed code on an NFP vNIC.

## Important APIs and Data Structures
`nfp_bpf_dev_ops` exposes the core BPF offload callbacks: verifier instruction hook, finalize, verifier optimization replace/remove hooks, prepare, translate, and destroy.

`nfp_ndo_bpf()` handles netdev BPF map allocation/free commands. `nfp_net_bpf_offload()` loads, starts, reloads, or stops an offloaded program on a vNIC. `nfp_bpf_event_output()` delivers async firmware perf events into kernel BPF event output.

Map helpers include `nfp_bpf_map_alloc()`, `nfp_bpf_map_free()`, and map device ops for get-next-key, lookup, update, and delete. They use `struct nfp_bpf_map` and firmware control-message APIs from `cmsg.c`.

Neutral-map pointer helpers (`nfp_map_ptrs_record()`, `nfp_map_ptrs_forget()`) keep referenced non-device maps alive while a translated program can use their ids.

Program helpers (`nfp_bpf_verifier_prep()`, `nfp_prog_prepare()`, `nfp_bpf_translate()`, `nfp_bpf_destroy()`) allocate `struct nfp_prog`, create per-instruction metadata, call JIT preparation/translation, expose the JIT image to core BPF, and clean all resources.

## Control Flow
Prepare allocates `nfp_prog`, initializes the metadata list from BPF instructions, stores app/type pointers, and calls `nfp_bpf_jit_prepare()`.

Translate rejects programs whose core verifier optimizations failed, allocates a max-size u64 instruction buffer from firmware `BPF_MAX_LEN`, calls `nfp_bpf_jit()`, publishes `jited_len`/`jited_image`, and records neutral map pointers.

Map allocation validates firmware map capability, unsupported flags/NUMA, map type, global map/element limits, key/value/element sizing, allocates private state including `use_map[]`, allocates a firmware table, installs device ops, and updates counters/list state.

Map updates/lookups byte-swap words marked as atomic counters because the NFP atomic engine expects big-endian values; updates also record non-zero initialization risk for future atomic use.

Program load checks MTU packet-boundary access, stack size, program length, relocates the image for the target vNIC, DMA maps it, writes firmware size/address registers, and triggers BPF reconfiguration. Start/stop toggle the datapath BPF control bit.

`nfp_net_bpf_offload()` validates offload-device match, live reload capability, and whether another BPF mode is already active before load/start/stop.

## Dependencies
The file depends on Linux BPF offload/map APIs, TC action headers for classifier context, DMA APIs, NFP net control registers/reconfig, CCM/cmsg APIs, and `jit.c`/`verifier.c` through `main.h` prototypes.

## Integration Points
`main.c` registers `nfp_ndo_bpf()` and calls `nfp_net_bpf_offload()` from TC and XDP paths. `cmsg.c` performs firmware map operations. `verifier.c` and `jit.c` run through `nfp_bpf_dev_ops`. Firmware event messages from `cmsg.c` call `nfp_bpf_event_output()`.

## Risks
Map accounting must stay balanced across firmware allocation failures and free paths. Atomic endian handling depends on verifier-populated `use_map[]`; non-zero updates before atomic use are rejected to avoid inconsistent counters. Neutral-map records use RCU and refcounts; missing `synchronize_rcu()` would risk use-after-free. Program reload requires firmware relocation support. DMA load writes firmware registers before reconfig and must unmap/free in all paths. `nfp_bpf_translate()` returns raw JIT errors in some allocation paths but converts translation failures inside JIT to `-EINVAL`.

## Test/Build Signals
Build signals include complete BPF offload ops registration and map dev ops. Runtime tests should cover map create/free limits, array delete rejection, map byte-swap behavior for atomic counters, lookup/update/delete/get-next through firmware, perf-event output with neutral maps, verifier prepare/translate/destroy cleanup, program load/stop/reload, firmware without live reload, MTU-boundary rejection, stack/program length rejection, and DMA/reconfig error handling.
