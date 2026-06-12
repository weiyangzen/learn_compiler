# Research: sources/linux/include/uapi/linux/isst_if.h

## Purpose
`isst_if.h` defines the ioctl ABI for Intel Speed Select Technology control. It lets user space query platform capabilities, map Linux CPUs to PUNIT CPUs, issue PUNIT MMIO/mailbox/MSR operations, and manage SST Core Power, CLOS, performance profile, base-frequency, and turbo-frequency features.

## Important APIs/Data Structures
Platform and low-level command structures include `isst_if_platform_info`, `isst_if_cpu_map`, `isst_if_io_reg`, `isst_if_mbox_cmd`, and `isst_if_msr_cmd`, plus flexible one-entry array wrappers for batched commands. Feature structures include `isst_core_power`, `isst_clos_param`, `isst_if_clos_assoc`, `isst_tpmi_instance_count`, `isst_perf_level_info`, `isst_perf_level_control`, `isst_perf_feature_control`, `isst_perf_level_data_info`, `isst_perf_level_fabric_info`, `isst_perf_level_cpu_mask`, `isst_base_freq_info`, and `isst_turbo_freq_info`. Ioctls use `ISST_IF_MAGIC`.

## Control Flow
User space first queries platform information to learn supported command paths and batch limits. It can then translate logical CPU IDs, issue batched register/mailbox/MSR commands, query or set core-power/CLOS state, enumerate TPMI instances, and query or change performance levels and associated CPU masks/frequencies.

## Dependencies
The header includes `<linux/types.h>` and depends on ioctl macros being available through userspace include ordering or transitive system headers.

## Integration Points
It integrates with Intel power/performance management tools, PUNIT firmware interfaces, TPMI-backed platform enumeration, CPU topology handling, and administrator utilities for SST-CP, SST-BF, SST-TF, and SST-PP.

## Risks
Several wrappers use one-element trailing arrays and require caller-sized allocations for batching. Many operations are socket/power-domain specific, so incorrect CPU or domain mapping can affect the wrong hardware scope. Set operations can change platform performance behavior and may be locked or unsupported by firmware/driver version.

## Test/Build Signals
Build checks should verify all ioctl structures and magic numbers. Runtime signals include platform-info success, CPU map round trips, read-only query commands on each supported interface, refusal of unsupported features, and correct command-count return values for batched requests.
