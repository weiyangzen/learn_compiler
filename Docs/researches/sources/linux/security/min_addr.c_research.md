# Research: sources/linux/security/min_addr.c

## Purpose
This file manages the minimum user mappable virtual address, combining the DAC-controlled sysctl value with the configured LSM minimum address.

## Important APIs/Data Structures
- `mmap_min_addr` is the effective protected low address.
- `dac_mmap_min_addr` is the sysctl-controlled DAC value initialized from `CONFIG_DEFAULT_MMAP_MIN_ADDR`.
- `update_mmap_min_addr()` sets the effective value to the maximum of DAC and `CONFIG_LSM_MMAP_MIN_ADDR` when present.
- `mmap_min_addr_handler()` handles writes to the sysctl.

## Control Flow
At pure initcall time, `mmap_min_addr_init()` registers `vm/mmap_min_addr` and computes the effective value. Sysctl writes require `CAP_SYS_RAWIO`, pass through `proc_doulongvec_minmax()`, and then recompute `mmap_min_addr`. Reads use the same proc handler path without the capability gate.

## Dependencies
The file depends on sysctl infrastructure, capability checks, min/max helpers, MM globals, and Kconfig defaults for DAC and LSM minimum addresses.

## Integration Points
The effective `mmap_min_addr` is consumed by memory-management and security checks that block low-address mappings. The sysctl exposes administrative tuning through `/proc/sys/vm/mmap_min_addr`.

## Risks
Incorrect recomputation could weaken low-memory mapping protection. Write authorization must stay tied to `CAP_SYS_RAWIO`. The LSM configured floor must not be bypassed by lowering the DAC sysctl value.

## Test/Build Signals
Tests should verify initial effective value, sysctl write permission failures without `CAP_SYS_RAWIO`, successful privileged updates, and that the effective value remains at least `CONFIG_LSM_MMAP_MIN_ADDR` when configured.
