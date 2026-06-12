# Research: sources/linux/tools/tracing/rtla/src/timerlat_aa.h

## Purpose
This header exposes the small public interface for timerlat auto-analysis.

## Important APIs/Data Structures
It declares `timerlat_aa_init(struct osnoise_tool *tool, int dump_task, enum stack_format stack_format)`, `timerlat_aa_destroy()`, and `timerlat_auto_analysis(int irq_thresh, int thread_thresh)`.

## Control Flow
Callers initialize auto-analysis after creating the AA trace tool, destroy it during timerlat cleanup, and invoke analysis after a threshold stop. The implementation owns all detailed event registration and per-CPU data.

## Dependencies
The declarations depend on `struct osnoise_tool` and `enum stack_format` being visible before inclusion; the implementation includes `timerlat.h`, which supplies those dependencies. Consumers usually include this after timerlat/osnoise headers.

## Integration Points
`timerlat.c` is the primary consumer: it initializes AA in `timerlat_enable()`, runs analysis in `timerlat_analyze()`, and destroys AA in `timerlat_free()`.

## Risks
Because the header does not include its own type dependencies, include order matters unless prior headers declare the required types. The interface also assumes a single process-global AA context in the implementation.

## Test/Build Signals
Compilation validates include ordering in consumers. Runtime validation is successful auto-analysis initialization, output, and cleanup during timerlat threshold tests.
