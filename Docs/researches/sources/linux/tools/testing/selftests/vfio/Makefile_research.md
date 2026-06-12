# Research: sources/linux/tools/testing/selftests/vfio/Makefile

## Purpose
Builds VFIO selftest binaries and stages helper scripts on supported architectures.

## Important APIs/Data Structures
Gates work to `aarch64`, `arm64`, and `x86_64`; declares generated programs for DMA mapping, MMIO mapping, iommufd setup, PCI device/driver tests, and init perf; includes scripts as `TEST_FILES`; includes `../lib.mk` and `lib/libvfio.mk`.

## Control Flow
On unsupported architectures it includes `../lib.mk` and does nothing else. On supported architectures it sets include/dependency flags, links each test with `$(LIBVFIO_O)`, includes generated dependency files, and adds object/dependency outputs to cleanup.

## Dependencies
Depends on kernel headers, selftests make infrastructure, pthread linkage, the libvfio object list, and VFIO/iommufd runtime support for execution.

## Integration Points
Connects the local libvfio support library and VFIO test programs to kselftest build/run/install conventions.

## Risks
Architecture gating omits tests on other platforms. Some listed test sources are outside this work item, so this report only covers the Makefile wiring visible here. Runtime requires real assignable PCI devices.

## Test/Build Signals
Build signal is successful creation of `TEST_GEN_PROGS`; runtime scripts use the staged setup/run/cleanup shell helpers.
