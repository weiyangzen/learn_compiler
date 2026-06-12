# Research: sources/linux/tools/tracing/rtla/src/timerlat.h

## Purpose
This header defines timerlat-specific modes, parameters, and public functions shared by timerlat top/hist implementations, common RTLA runtime, auto-analysis, and BPF support.

## Important APIs/Data Structures
`enum timerlat_tracing_mode` defines `TRACING_MODE_BPF`, `TRACING_MODE_TRACEFS`, and `TRACING_MODE_MIXED`. `struct timerlat_params` embeds `common_params` and adds timerlat period, print-stack threshold, DMA latency, auto-analysis flags, deepest idle state, tracing mode, BPF action program path, and stack formatting. Public functions include `timerlat_apply_config()`, `timerlat_main()`, `timerlat_enable()`, `timerlat_analyze()`, and `timerlat_free()`.

## Control Flow
The header supports callback-driven flow: timerlat top/hist mode parsers allocate `struct timerlat_params`, `run_tool()` treats it as `common_params`, and timerlat code recovers the full object with `to_timerlat_params()`.

## Dependencies
It includes `osnoise.h`, so it inherits RTLA common and osnoise declarations. It also uses `enum stack_format`, defined in included trace-related headers through the common header chain.

## Integration Points
`timerlat.c`, timerlat top/hist implementations, `timerlat_aa.c`, and `timerlat_bpf.c` use this header to share parameter state and callbacks. `rtla.c` dispatches into `timerlat_main()`.

## Risks
The tracing mode enum affects major runtime behavior; mode selection must remain synchronized with BPF availability and trace-output/AA requirements. The embedded `common` member must remain compatible with `container_of`.

## Test/Build Signals
Compilation validates all timerlat consumers against the same structure. Runtime validation comes from running timerlat in BPF, tracefs, and mixed modes and checking that options map into `timerlat_params`.
