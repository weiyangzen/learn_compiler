# Research: sources/linux/tools/testing/selftests/iommu/iommufd_fail_nth.c

## Purpose

`iommufd_fail_nth.c` is an IOMMUFD fault-injection integrity test. It repeatedly runs successful IOMMUFD operation sequences while enabling `/proc/self/task/<tid>/fail-nth` at successive allocation/fault-injection points, looking for kernel WARN/OOPS/KASAN-style failures in error unwinding rather than validating normal functional results.

## Important APIs and Data Structures

- `struct fail_nth_state` tracks the per-task `fail-nth` proc file descriptor and current injection iteration.
- `TEST_FAIL_NTH()` wraps kselftest fixtures so each logical test is rerun across failure-injection positions.
- Constructors `setup_buffer()` and `setup_fault_injection()` allocate shared anonymous and memfd buffers and configure debugfs fault-injection knobs.
- Test bodies cover IOAS setup, IOVA range/allow/map/copy/unmap, mock domains, file-backed maps, two-domain filling, access read/write, access pinning, device/HWPT/vIOMMU/queue/fault/PASID object creation, and cleanup.

## Control Flow

Startup prepares buffers and attempts to configure `/sys/kernel/debug/failslab` and `fail_page_alloc`. Each `TEST_FAIL_NTH` first runs the operation sequence with no injection. It then loops: disables the previous injection point, advances the iteration, tears down and recreates the fixture, writes the new nth value when the test reaches `fail_nth_enable()`, and reruns the sequence. The loop stops once the kernel reports no more injected failure for that sequence, and the final non-injected result must still be success.

## Dependencies

The file depends on `iommufd_utils.h`, `kselftest_harness.h`, Linux IOMMUFD/VFIO headers, `/dev/iommu`, debugfs fault-injection support, `/proc/self/task/*/fail-nth`, `failslab`, `fail_page_alloc`, memfd/mmap, and the IOMMUFD selftest mock kernel backend.

## Integration Points

It complements `iommufd.c` by targeting error paths in the same ioctl families. The `fail_nth_enable()` placement lets each test skip setup work already proven in prior tests and focus injection on a specific kernel call chain. Kselftest reports skip if fault injection is unavailable.

## Risks

The test mutates global debugfs fault-injection settings and does not restore them fully. Kernel changes can increase the number of injection sites past the hard iteration cap, which may indicate a test-maintenance issue rather than a kernel bug. Failure-injection itself can fail on read/write to `fail-nth`, so the loop contains special handling that must remain aligned with procfs semantics.

## Test and Build Signals

Build success requires the IOMMU selftest headers and harness. Runtime success is skip when fault injection is unavailable, or a pass after sweeping all injection points without assertion failures, unexpected successful cleanup failures, leaked IOMMUFD references, or kernel warning splats.
