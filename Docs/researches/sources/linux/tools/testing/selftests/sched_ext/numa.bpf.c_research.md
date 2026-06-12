# Research: sources/linux/tools/testing/selftests/sched_ext/numa.bpf.c

## Purpose
Implements a NUMA-aware sched_ext scheduler to validate node-aware CPU selection and DSQ operations.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, compatibility variable `__COMPAT_SCX_PICK_IDLE_IN_NODE`, callbacks `numa_select_cpu`, `numa_enqueue`, `numa_dispatch`, `numa_init`, and `numa_exit`.

## Control Flow
`select_cpu` identifies the previous CPU node, tries to pick an idle CPU in that node, falls back to any CPU in the node, validates node membership and idle state, and returns it. `enqueue` inserts into a per-node DSQ; `dispatch` moves from the current CPU node DSQ. Init creates a DSQ per NUMA node.

## Dependencies
Depends on sched_ext NUMA compatibility helpers, cpumask helpers, per-node DSQ creation, and UEI recording.

## Integration Points
Paired with `numa.c`, which loads the scheduler with compatible enum setup and attaches it briefly.

## Risks
Systems with one node still exercise basic paths but limited NUMA behavior. Compatibility shims must match kernel support for node-aware helpers.

## Test/Build Signals
Pass is clean UEI state after attach/detach; build requires the NUMA compatibility helpers to compile.
