# Research: sources/linux/tools/tracing/rtla/src/osnoise_top.c

## Purpose
This file implements `rtla osnoise top` and the `hwnoise` summary mode. It collects osnoise trace events per CPU and prints a live or final top-style summary of runtime, noise, available CPU percentage, maximum samples, and interference counts.

## Important APIs/Data Structures
`struct osnoise_top_cpu` stores per-CPU accumulated runtime, noise, max noise/sample, hardware/NMI/IRQ/softirq/thread counters, and cycle count. `struct osnoise_top_data` owns the per-CPU array. Key functions include `osnoise_top_handler()`, `osnoise_top_header()`, `osnoise_top_print()`, `osnoise_print_stats()`, `osnoise_top_parse_args()`, `osnoise_top_apply_config()`, and `osnoise_init_top()`.

## Control Flow
`osnoise_top_parse_args()` allocates params, initializes actions, applies hwnoise defaults when invoked as `hwnoise`, and parses runtime/period/threshold/trace/event/action/common options. `osnoise_init_top()` allocates mode data and registers the `ftrace:osnoise` event handler. During `top_main_loop()`, each event updates sums and maxima; printing clears the terminal when appropriate, emits a header, and prints monitored CPUs.

## Dependencies
It depends on getopt, signal/time/libc headers, osnoise/common helpers, libtraceevent field extraction, and root tracefs access. `hwnoise` mode additionally toggles `OSNOISE_IRQ_DISABLE` via `osnoise_set_irq_disable()`.

## Integration Points
`osnoise_top_ops` is consumed by `run_tool()`, `osnoise_main()`, and `hwnoise_main()`. It shares common action, trace-output, scheduling, cgroup, and CPU selection behavior through `common.c`.

## Risks
CPU availability percentage divides by accumulated runtime; CPUs without runtime are skipped. The handler assumes expected osnoise event fields exist. Pretty terminal clearing can be disruptive outside terminals, but is gated by `isatty()` and quiet/debug state.

## Test/Build Signals
Signals include `rtla osnoise top`, `rtla hwnoise`, quiet/final summary behavior, correct per-CPU rows under selected CPU masks, hwnoise IRQ-disable config, and trace save/action behavior on thresholds.
