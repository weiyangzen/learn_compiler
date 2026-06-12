# Research: sources/linux/tools/testing/selftests/mm/rmap.c

## Purpose
This harness tests reverse-map behavior through page migration in complex process trees. It checks that anonymous, shared-memory, file-backed, and KSM-merged mappings continue to resolve to the expected migrated PFN across forked descendants.

## Important APIs/data structures
`struct global_data` carries worker selection state, semaphore and pipe descriptors, mapping metadata, backend type, callback hooks, and a shared `expected_pfn`. Callback typedefs `prepare_fn`, `work_fn`, and `check_fn` let each fixture configure the same process-tree workflow. Constants `TOTAL_LEVEL`, `MAX_CHILDREN`, `FAIL_ON_CHECK`, and `FAIL_ON_WORK` define the tree and result reporting.

## Control flow
Each test maps or prepares a one-page region and assigns callbacks before calling `propagate_children()`. That function builds a random process tree, chooses one worker path, waits until all processes exist, has the worker migrate or KSM-merge/migrate the page, then releases the other processes to check their local PFNs. The root aggregates child exit status and reports worker failures as skips or check failures as assertions.

## Dependencies
The file depends on libnuma (`numa_available`, `numa_all_nodes_ptr`, `move_pages`), System V semaphores, pipes, POSIX shared memory, normal files, KSM helpers from `vm_util.h`, `/proc/self/pagemap`, and `prctl(PR_SET_MEMORY_MERGE)` for the KSM case.

## Integration points
`run_vmtests.sh` runs it as `./rmap` under the `rmap` category. The test stresses kernel rmap and migration-entry code for private anonymous pages, shared file-backed mappings, tmpfs/shared-memory mappings, and KSM pages observed by multiple processes.

## Risks
The suite requires at least two NUMA nodes and can skip on systems without NUMA. Migration is best effort and retries up to 100 times; persistent migration failure becomes a worker skip. Random process-tree shape can vary coverage. Temporary shm and files use fixed prefixes and must be cleaned in teardown.

## Test/build signals
Build success requires libnuma headers and link flags in the surrounding selftest build. Runtime pass means all non-worker descendants observe the expected PFN after migration. Skips indicate missing NUMA, insufficient nodes, failed KSM sysfs access, unsupported `PR_SET_MEMORY_MERGE`, or worker migration failure.
