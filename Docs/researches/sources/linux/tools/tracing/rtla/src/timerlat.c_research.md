# Research: sources/linux/tools/tracing/rtla/src/timerlat.c

## Purpose
This file implements timerlat-specific configuration, enablement, analysis, cleanup, and command dispatch. It bridges common RTLA runtime with timerlat tracer settings, BPF collection, auto-analysis, user/kernel workload choice, CPU DMA latency control, and optional CPU idle-state control.

## Important APIs/Data Structures
Key public functions are `timerlat_apply_config()`, `timerlat_enable()`, `timerlat_analyze()`, `timerlat_free()`, and `timerlat_main()`. Important state includes static `dma_latency_fd` and `struct timerlat_params` fields such as `mode`, `timerlat_period_us`, `print_stack`, `dma_latency`, `no_aa`, `dump_tasks`, `deepest_idle_state`, and `bpf_action_program`.

## Control Flow
`timerlat_apply_config()` chooses BPF, mixed, or tracefs mode based on `RTLA_NO_BPF`, event availability, and `timerlat_bpf_init()`, loads optional BPF action programs, sets timerlat period and print-stack config, selects user or kernel workload, and applies common config. `timerlat_enable()` applies DMA latency and idle-state settings, initializes auto-analysis unless disabled, starts record/AA/tool traces or attaches BPF, and sets tracefs stop thresholds when not in BPF-only mode. `timerlat_analyze()` runs auto-analysis when tracing stopped. `timerlat_free()` restores resources and destroys BPF/AA state. `timerlat_main()` dispatches default, `top`, or `hist`.

## Dependencies
It depends on tracefs, osnoise context setters, timerlat auto-analysis, timerlat BPF helpers, libcpupower support when available, and `/dev/cpu_dma_latency`.

## Integration Points
Timerlat top/hist mode files provide `timerlat_top_ops` and `timerlat_hist_ops` consumed by `run_tool()`. This file supplies shared timerlat callbacks used by those modes. It also integrates with generated BPF skeleton support through `timerlat_bpf.h`.

## Risks
BPF fallback changes collection semantics; tracefs-only mode cannot use BPF action programs. CPU idle-state and DMA latency changes must be restored on cleanup; early failures can leave partial state if cleanup paths are missed. User/kernel workload auto-selection depends on `timerlat_fd` availability on CPU0.

## Test/Build Signals
Signals include `rtla timerlat`, `rtla timerlat top`, `rtla timerlat hist`, `RTLA_NO_BPF=1` fallback, successful BPF attach when supported, auto-analysis output after threshold stop, and restoration of DMA latency/idle state after exit.
