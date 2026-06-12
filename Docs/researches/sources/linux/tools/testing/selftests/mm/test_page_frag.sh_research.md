# Research: sources/linux/tools/testing/selftests/mm/test_page_frag.sh

## Purpose
This shell wrapper loads the `page_frag_test.ko` module with preset or user-provided parameters to test page fragment allocator behavior, including smoke, aligned allocation, and nonaligned allocation cases.

## Important APIs/data structures
Key variables include `DRIVER="./page_frag/page_frag_test.ko"`, `TEST_CPU_0`, `TEST_CPU_1`, `NR_TEST`, `SMOKE_PARAM`, `NONALIGNED_PARAM`, and `ALIGNED_PARAM`. Functions include `check_test_requirements()`, `run_smoke_check()`, `run_nonaligned_check()`, `run_aligned_check()`, `validate_passed_args()`, `run_manual_check()`, `check_test_failed_prefix()`, and `run_test()`.

## Control flow
The script selects one or two CPUs from `/proc/cpuinfo`, scales iteration count based on CPU availability, checks root and `insmod`, then runs a named preset or validates manual module parameters against `modinfo`. After insertion, it scans `dmesg` for `page_frag_test failed:` and exits failure if the module reported an error.

## Dependencies
It depends on bash, root access, `insmod`, `modinfo`, `dmesg`, `/proc/cpuinfo`, and a built `./page_frag/page_frag_test.ko` module. Manual parameter validation depends on module parameter names exposed by `modinfo`.

## Integration points
`run_vmtests.sh` invokes this wrapper three times under the `page_frag` category: `smoke`, `aligned`, and `nonaligned`. The wrapper is the userspace entry point for kernel module tests of page fragment push/pop CPU and alignment behavior.

## Risks
The script inserts the module but does not explicitly remove it afterward, relying on module behavior or the broader environment. Failure detection is based on a dmesg substring, which can include stale messages from previous runs. CPU parsing assumes `/proc/cpuinfo` has `processor` lines with simple numeric fields.

## Test/build signals
Skip code 4 indicates missing root, `insmod`, or the compiled module. Success prints `Done.` and points to the kernel ring buffer. Failure exits 1 when dmesg contains the failure prefix or when invalid manual parameters are supplied.
