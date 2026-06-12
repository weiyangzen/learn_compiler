# Research: sources/linux/drivers/infiniband/hw/hfi1/debugfs.c

## Purpose

This file implements HFI1 debugfs observability and maintenance controls. It creates driver-wide and per-device debugfs trees, exposes opcode/QP/context/SDMA/PIO/counter state, provides low-level port maintenance files for ASIC resource flags, DC8051 memory, LCB CSRs, I2C/QSFP access, and expansion ROM write protection, and attaches fault-injection debugfs support.

## Important APIs/Data Structures

- `hfi1_dbg_root` is the driver debugfs root.
- Seq-file handlers expose `opcode_stats`, `tx_opcode_stats`, `ctx_stats`, `qp_stats`, `sdes`, `rcds`, `pios`, `sdma_cpu_list`, `driver_stats_names`, and `driver_stats`.
- Raw read/write handlers expose device counters, port counters, ASIC flags, DC8051 memory, LCB CSRs, I2C chains, QSFP pages, QSFP dumps, and `exprom_wp`.
- `struct counter_info` binds file names to file operations for device-level and port-level files.
- Public entry points are `hfi1_dbg_init()`, `hfi1_dbg_exit()`, `hfi1_dbg_ibdev_init()`, and `hfi1_dbg_ibdev_exit()`.

## Control Flow

- Driver debugfs setup starts in `hfi1_dbg_init()`, which creates the root directory and driver stats files.
- Per-device setup in `hfi1_dbg_ibdev_init()` creates `hfi1_<unit>` plus a unit symlink, then registers seq files, device counter files, and per-port files.
- Seq files iterate over contexts, QPs, SDMA engines, send contexts, CPUs, or statistic names and print the current view using helper dump functions.
- Writable maintenance files parse user input, acquire chip resources where needed, perform the hardware operation, update file offsets, and release resources on close.
- Teardown runs `hfi1_fault_exit_debugfs()`, removes the symlink and device subtree, and finally removes the driver root in `hfi1_dbg_exit()`.

## Dependencies

- Linux debugfs, seq_file, user copy helpers, fault injection, RCU, and file operation APIs.
- HFI1 internals from `hfi.h`, `trace.h`, `device.h`, `qp.h`, `sdma.h`, and `fault.h`.
- Hardware helper functions such as `read_csr()`, `write_csr()`, `read_lcb_csr()`, `write_lcb_csr()`, `read_8051_data()`, `i2c_read()`, `i2c_write()`, `qsfp_read()`, `qsfp_write()`, and counter readers.

## Integration Points

- The class name from `device.c` is used to name per-device debugfs directories.
- Counter output integrates with tools that expect stable counter name and value files.
- Fault injection support is nested under each device debugfs tree.
- I2C/QSFP and EPROM write-protect controls share chip resource locking with firmware/EPROM paths.

## Risks

- Writable debugfs files can touch low-level hardware state; resource acquisition and release are essential to avoid racing firmware, EPROM, or I2C operations.
- The I2C debugfs offset encodes both address and offset, so accidental `cat` or `cp` style access is rejected by checking address zero.
- `exprom_wp` uses a global in-use bit and disables write protection until close; leaked open files or failed release paths would leave hardware writable longer than intended.
- Seq iteration over live contexts and QPs must respect RCU and reference rules to avoid use-after-free while debugging active devices.

## Test/Build Signals

- Build signal requires `CONFIG_DEBUG_FS` paths and file operation definitions to compile.
- Runtime signals include `/sys/kernel/debug/hfi1/driver_stats`, per-device directories, readable opcode/context/QP/SDMA/PIO files, and working counter name/value pairs.
- Hardware maintenance paths can be smoke-tested with aligned LCB reads, bounded DC8051 reads, and resource flag reads without mutating state.
