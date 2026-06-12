# Research: sources/linux/kernel/trace/rv/monitors/sched/sched.h

## Purpose
Declares the exported `sched` container monitor object so child monitor modules can register beneath it.

## Important APIs/Data Structures
- `extern struct rv_monitor rv_sched;` is the single public declaration.

## Control Flow
- There is no executable control flow; inclusion provides the parent monitor symbol to child monitor sources.

## Dependencies
- Depends on the public `struct rv_monitor` declaration being visible to including sources.

## Integration Points
- Included by child monitors that call `rv_register_monitor(..., &rv_sched)`.

## Risks
- If the declaration and definition diverge, child modules cannot link against the intended container.

## Test/Build Signals
- Build signal is successful linkage of child monitors that reference the container symbol.
