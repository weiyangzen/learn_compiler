# Research: sources/linux/tools/sched/dl_bw_dump.py

## Purpose
This drgn script dumps deadline scheduler runqueue bandwidth accounting for online CPUs. It focuses on fields inside each CPU's `struct dl_rq`.

## Important APIs/Data Structures
The main function `print_dl_bws_info()` reads `prog['runqueues']`, iterates CPUs with `for_each_possible_cpu(prog)`, resolves each per-CPU runqueue with `per_cpu()`, checks `rq.online`, and prints `rq.dl.running_bw`, `this_bw`, `extra_bw`, `max_bw`, and `bw_ratio`.

## Control Flow
The script parses no functional arguments, then calls `print_dl_bws_info()`. For each possible CPU, it skips offline runqueues and prints the deadline bandwidth fields for online ones. Per-CPU processing is wrapped in exception handlers for memory faults, missing attributes, and generic errors.

## Dependencies
It requires drgn, kernel debug/BTF data, access to live or dump kernel memory, and scheduler structures with `runqueues`, `rq.online`, and `rq.dl` fields.

## Integration Points
It integrates with live scheduler diagnostics and can be invoked with `sudo drgn dl_bw_dump.py`. The output helps compare deadline bandwidth accounting across CPUs.

## Risks
Kernel structure drift can raise `AttributeError`, especially if `dl_rq` fields change. The script imports `os` but does not use it. It labels one missing-attribute message as `root_domain`, which appears copied from a related script and may be misleading here.

## Test/Build Signals
There is no build step. Success starts with `Retrieving dl_rq bandwidth accounting information:` and emits per-online-CPU field dumps. Fault and attribute messages are printed inline without aborting the whole scan.
