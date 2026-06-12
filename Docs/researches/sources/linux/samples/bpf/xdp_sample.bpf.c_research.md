# Research: sources/linux/samples/bpf/xdp_sample.bpf.c

## Purpose
- Shared BPF-side statistics collector for XDP samples, attaching to XDP tracepoints and incrementing per-CPU counters for redirects, exceptions, cpumap/devmap activity, and errors.

## Important APIs/Data Structures
- `map_data` and shared maps from `xdp_sample.bpf.h`/`xdp_sample_shared.h` store `struct datarec` counters.
- `nr_cpus`, `from_match[]`, `to_match[]`, and `cpumap_map_id` are global configuration values patched by user space.
- `xdp_get_err_key()` maps negative redirect errors to statistic indexes.
- `xdp_redirect_collect_stat()` updates redirect/error counters.
- Tracepoint programs include `tp_xdp_redirect_err`, `tp_xdp_redirect_map_err`, `tp_xdp_redirect`, `tp_xdp_redirect_map`, `tp_xdp_cpumap_enqueue`, `tp_xdp_cpumap_kthread`, `tp_xdp_exception`, and `tp_xdp_devmap_xmit*`.

## Control Flow
- Each tracepoint filters events through configured interface/map match arrays, then increments the relevant per-CPU counter.
- Redirect error tracepoints classify errno values; cpumap and devmap tracepoints account enqueue, drops, processed, and xmit results.
- The program never changes packet behavior; it observes tracepoints only.

## Dependencies
- Depends on BTF tracepoint (`tp_btf`) attachment, shared counter headers, and per-CPU array maps.
- Requires user-space initialization to set match filters and attach the selected tracepoints.

## Integration Points
- Used by XDP sample user helpers and programs such as the router sample for consistent statistics output.
- The `DEFINE_SAMPLE_INIT` macro in user space attaches these tracepoint programs by name.

## Risks
- Tracepoint signatures and available events depend on kernel version.
- Incorrect match-array configuration can silently filter out desired events.

## Test/Build Signals
- Runtime signal is non-zero shared stats printed by `xdp_sample_user.c` consumers.
- Build signal is skeleton generation and BPF verification for all tracepoint sections.
