# Research: sources/linux/arch/parisc/kernel/perf_event.c

## Purpose
`perf_event.c` is a minimal PA-RISC hook for the generic Linux `perf_event` subsystem. Its only job in this file is to produce a kernel callchain by unwinding the current task's stack when perf sampling needs stack traces.

## Important APIs/Data Structures
The only function is `perf_callchain_kernel(struct perf_callchain_entry_ctx *entry, struct pt_regs *regs)`. Its main working structure is `struct unwind_frame_info info`, managed through the PA-RISC unwinder helpers `unwind_frame_init_task` and `unwind_once`. The other important API is `perf_callchain_store`, which appends IPs to the generic perf callchain buffer.

## Control Flow
The function initializes unwinding for `current` and then loops until the unwinder fails or returns an empty instruction pointer. On each step it filters out non-kernel text addresses using `__kernel_text_address`; valid kernel IPs are pushed into the callchain buffer until `perf_callchain_store` reports that the destination is full, at which point the function returns early.

## Dependencies
This file depends on generic perf-event headers and the PA-RISC unwinder in `<asm/unwind.h>`. It currently ignores the incoming `regs` argument for initialization, instead starting from the current task context.

## Integration Points
The integration point is direct: the generic perf core calls this architecture hook when building kernel callchains for samples. Correct behavior therefore depends on the PA-RISC unwinder producing stable frame-by-frame IPs for running kernel contexts.

## Risks
The implementation is intentionally sparse, which leaves little room for policy bugs but does make assumptions. Ignoring `regs` may limit precision in contexts where a sampled register frame would be a better unwind anchor than `current`. The code also inherits all unwinder limitations; if unwinding fails in interrupt-heavy or frame-unusual code, callchains truncate rather than degrade gracefully.

## Test/Build Signals
Build-time validation is simple: the file is tiny and compiles as long as perf and unwinder interfaces match. Runtime validation comes from perf stack samples on PA-RISC showing plausible kernel callchains and stopping cleanly at non-kernel or exhausted frames. There are no local tests in the file.
