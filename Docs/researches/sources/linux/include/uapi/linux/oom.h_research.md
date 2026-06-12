# Research: sources/linux/include/uapi/linux/oom.h

## Purpose
This header defines userspace-visible constants for Linux out-of-memory killer adjustment interfaces.

## Important APIs/Data Structures
`OOM_SCORE_ADJ_MIN` and `OOM_SCORE_ADJ_MAX` define the valid range for `/proc/<pid>/oom_score_adj`, where the minimum disables OOM killing for the process. `OOM_DISABLE`, `OOM_ADJUST_MIN`, and `OOM_ADJUST_MAX` define legacy `/proc/<pid>/oom_adj` values.

## Control Flow
There are no functions or structs. Userspace writes values in the defined ranges to procfs OOM adjustment files, and kernel OOM selection logic interprets those values.

## Dependencies
The header has no include dependencies beyond its guard.

## Integration Points
The constants are used by service managers, container runtimes, init systems, and workload managers that tune OOM killer priority through procfs.

## Risks
The legacy `oom_adj` range differs from `oom_score_adj`, and callers must not mix them. Setting the minimum can make a process unkillable by the OOM killer, which may destabilize a system if overused.

## Test/Build Signals
Build tests only need constant visibility. Runtime validation can write boundary values to procfs for a test process and confirm invalid out-of-range values are rejected by the kernel.
