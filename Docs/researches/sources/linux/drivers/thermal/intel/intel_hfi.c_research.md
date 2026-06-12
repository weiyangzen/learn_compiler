# Research: sources/linux/drivers/thermal/intel/intel_hfi.c

## Purpose
This file implements Intel Hardware Feedback Interface support. It programs per-package HFI tables, processes package thermal HFI update interrupts, copies hardware capability data, and sends CPU performance/efficiency capability updates to user space through thermal netlink.

## Important APIs/Data Structures
Key structures are `struct hfi_instance` for one package table, `struct hfi_cpu_info` for per-CPU table row linkage, `struct hfi_features` for CPUID-derived layout, and packed table structures `hfi_hdr` and `hfi_cpu_data`. Public entry points are `intel_hfi_init()`, `intel_hfi_online()`, `intel_hfi_offline()`, and `intel_hfi_process_event()`.

## Control Flow
Initialization parses CPUID leaf 6, allocates one HFI instance per package, creates a single-thread update workqueue, registers a thermal netlink notifier, and registers syscore PM ops. CPU online links the CPU to its package instance, allocates hardware/local tables on first use, initializes locks and delayed work, and enables HFI when netlink clients exist. Interrupt processing checks the HFI updated bit, serializes per package, copies the hardware table to the local table, clears the package interrupt status, and queues delayed work that emits thermal netlink capability events in chunks.

## Dependencies
The code depends on x86 CPUID/MSRs, topology, CPU hotplug callers in thermal throttling code, thermal netlink, syscore PM, and `thermal_clear_package_intr_status()`.

## Integration Points
`therm_throt.c` initializes HFI, calls online/offline hooks, and forwards package thermal HFI interrupts. Thermal netlink bind/unbind events control whether HFI is enabled for online package instances.

## Risks
HFI table memory is intentionally retained because some processors remember previous table addresses. Package indexing assumes topology packages match HFI instance scope. If no thermal netlink clients are bound, HFI remains disabled even with online CPUs.

## Test/Build Signals
Runtime signals include CPUID HFI feature detection, successful CPU hotplug linkage, HFI MSR programming when a thermal netlink client binds, and `thermal_genl_cpu_capability_event()` emissions after HFI update interrupts.
