# Research: sources/linux/lib/dhry_run.c

## Purpose
This file implements the kernel module front end for running the Dhrystone benchmark. It exposes module parameters to trigger the benchmark and choose an iteration count.

## Important APIs/Data Structures
Key module parameters are `run` with custom `run_ops` and `iterations`. The main local functions are `dhry_benchmark()`, `dhry_run_set()`, and module initializer `dhry_init()`. `DHRY_VAX` is used to convert Dhrystones per second into DMIPS.

## Control Flow
When `run` is set or the module initializes with `run=true`, `dhry_benchmark()` pins the current CPU with `get_cpu()`. If `iterations` is positive it runs exactly that count; otherwise it doubles from `DHRY_VAX` until `dhry()` stops returning `-EAGAIN`. It releases the CPU and logs Dhrystones per second, DMIPS, or an error.

## Dependencies
The file depends on `dhry.h`, module infrastructure, module parameters, kernel logging, SMP CPU pinning, and system state checks.

## Integration Points
It is the user-facing control point for the benchmark module. `dhry_run_set()` can run the benchmark immediately after boot when the system is running, and `module_init()` handles boot/module-load execution.

## Risks
The benchmark runs synchronously in the parameter setter or init path and can consume CPU for a noticeable period. Auto-iteration can still fail if the benchmark never reaches the minimum duration. Results are CPU-local because the code pins to the current CPU.

## Test/Build Signals
Signals include module build/load success, parameter writes to `run`, fixed-iteration runs, auto-iteration runs that avoid `-EAGAIN`, and sane log output including CPU number and DMIPS.
