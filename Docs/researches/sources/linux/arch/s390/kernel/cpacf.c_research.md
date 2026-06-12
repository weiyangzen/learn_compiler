# Research: sources/linux/arch/s390/kernel/cpacf.c

## Purpose
This file exposes CPACF capability and authorization-query data in sysfs under the CPU subsystem.

## Important APIs/data structures
The file’s surface is macro-generated. `CPACF_QUERY()` builds binary sysfs readers for raw capability masks, while `CPACF_QAI()` builds readers for authorization-info records. The resulting exported files are assembled into `cpacf_attrs`, wrapped by `cpacf_attr_grp`, and installed by `cpacf_init()`.

## Control flow
Each generated read handler executes either `cpacf_query()` or `cpacf_qai()` for a specific instruction family, returns `-EOPNOTSUPP` if the query is unavailable, and otherwise copies the raw mask/query-info structure into the userspace read buffer with `memory_read_from_buffer()`. `cpacf_init()` locates the CPU root device and creates the sysfs group under it.

## Dependencies
It depends on the CPU bus subsystem, sysfs support, and `asm/cpacf.h` for query primitives and mask types.

## Integration points
It integrates with administrators, diagnostics, or crypto libraries that need a userspace-readable view of which CPACF instructions and authorization states are present on the running machine.

## Risks
The interface intentionally exports raw binary structures, not normalized text, so consumers must know the mask layouts. The sysfs group is only created if the CPU root device is available, and unsupported instructions surface as read-time `-EOPNOTSUPP`.

## Test/build signals
There are no direct tests. Build confidence comes from successful sysfs attribute generation. Runtime validation is the presence of the `cpacf` sysfs group and coherent raw query data on supported systems.
