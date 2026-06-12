# Research: sources/linux/arch/powerpc/platforms/powernv/opal-nvram.c

## Purpose
`opal-nvram.c` binds PowerNV NVRAM access to OPAL firmware calls and plugs those operations into the PowerPC machine descriptor.

## Important APIs/Data Structures
- `opal_nvram_read()`, `opal_nvram_write()`, `opal_nvram_size()`: machine-level NVRAM callbacks.
- `nvram_size`: cached size discovered from the `ibm,opal-nvram` node.
- `nvram_scan_partitions()` and `nvram_init_oops_partition()`: log/oops partition helpers triggered after init.

## Control Flow
- `opal_nvram_init()` locates the compatible node, reads `#bytes`, logs the discovered size, and installs NVRAM callbacks into `ppc_md`.
- Reads clip requests to the device size and call `opal_read_nvram(__pa(buf), count, off)`.
- Writes loop on `OPAL_BUSY` and `OPAL_BUSY_EVENT`, sleeping or busy-waiting depending on interrupt state, and poll events when required.
- `opal_nvram_init_log_partitions()` runs later via `machine_arch_initcall` to scan partitions and initialize the oops partition.

## Dependencies
- OPAL NVRAM firmware APIs.
- PowerPC machine descriptor `ppc_md`.
- Linux delay helpers and OF parsing.

## Integration Points
- Once initialized, generic PowerPC NVRAM users go through these callbacks.
- Oops/persistent log partition support depends on the late partition scan initcall.

## Risks
- The read/write path assumes the caller-provided buffer is suitable for `__pa()`.
- Firmware busy handling is polling-based and can be slow in panic or interrupt-disabled contexts.
- Errors are flattened to `-EIO`, losing detailed firmware status.

## Test/Build Signals
- Boot should print `OPAL nvram setup, <size> bytes`.
- Partition scan runs at `machine_arch_initcall(powernv, opal_nvram_init_log_partitions)`.
- Functional signals include successful NVRAM reads/writes and oops partition creation.
