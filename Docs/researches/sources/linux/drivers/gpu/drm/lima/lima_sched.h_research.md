# Research: sources/linux/drivers/gpu/drm/lima/lima_sched.h

## Purpose
Declares Lima scheduler-facing task, context, pipe, and error structures plus public scheduler APIs shared by Lima execution engines.

## Important APIs/Data Structures
Defines `struct lima_sched_task` with DRM job base, VM, frame data, BO array, heap, recoverable flag, and pipe fence. `struct lima_sched_pipe` wraps `drm_gpu_scheduler`, fence sequencing, current task/VM, hardware IP arrays for MMU/L2/processor units, callback hooks, IRQ/error state, task slab, and recovery work.

## Control Flow
The header does not execute logic except the inline `lima_sched_pipe_mmu_error()`, which marks a pipe error and calls the pipe MMU error callback. It defines the contract used by `lima_sched.c` and hardware-specific schedulers.

## Dependencies
Depends on DRM GPU scheduler, kernel lists, xarray headers, and Lima forward declarations. It intentionally avoids full hardware definitions by forward declaring `struct lima_ip`.

## Integration Points
Integration centers on the callback table: task validate/run/fini/error/MMU error/recover/mask IRQ are supplied by engine code, while common scheduling code uses them uniformly. The pipe arrays bind scheduler instances to physical MMU, L2, processor, and broadcast IP blocks.

## Risks
The callback contract is implicit; missing or mismatched callbacks can crash or leave hardware running. Array max constants require hardware discovery to respect bounds. `current_task` and `current_vm` are shared state that must be updated only through scheduler-controlled paths.

## Test/Build Signals
Compile-time coverage is from Lima engine objects including this header. Runtime signals include correct job submission, MMU error recovery, and absence of callback null dereferences.
