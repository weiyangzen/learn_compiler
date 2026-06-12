# Research: sources/linux/tools/testing/selftests/sched_ext/reload_loop.c

## Purpose
Stress-tests repeated sched_ext scheduler attach/detach from multiple threads.

## Important APIs/Data Structures
Uses the generated `maximal` skeleton, global `skel`, two pthreads, `force_exit`, and struct_ops attach/destroy loop.

## Control Flow
Setup opens and loads the maximal scheduler, disables autoattach on its struct_ops map, and attaches the skeleton. Run starts two threads; each repeatedly attaches `maximal_ops` and destroys the link until the loop completes or exit is requested. Cleanup destroys the skeleton.

## Dependencies
Depends on pthreads, libbpf, generated maximal skeleton, and sched_ext runner utilities.

## Integration Points
Registered as `reload_loop`; reuses the broad `maximal.bpf.c` scheduler rather than its own BPF file.

## Risks
Concurrent attach/detach stresses global sched_ext single-scheduler constraints and can expose races. The shared skeleton/map is accessed by multiple threads.

## Test/Build Signals
Pass is both reload threads joining without errors.
