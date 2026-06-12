# Research: sources/linux/drivers/infiniband/hw/hfi1/fault.c

## Purpose

This file implements debugfs-driven packet fault injection for HFI1 transmit and receive paths. It lets developers enable probabilistic failures, restrict faults by direction or opcode, suppress selected error logs, track per-opcode fault counts, and expose fault state through debugfs.

## Important APIs/Data Structures

- Direction bits `HFI1_FAULT_DIR_TX`, `HFI1_FAULT_DIR_RX`, and `HFI1_FAULT_DIR_TXRX` filter fault injection.
- Seq-file handlers expose `fault_stats`, combining opcode traffic counters with injected fault counts.
- `fault_opcodes_read()` and `fault_opcodes_write()` manage the opcode bitmap using comma-separated values and ranges, with `-` prefixes to remove and `-1` to clear.
- Public functions are `hfi1_fault_init_debugfs()`, `hfi1_fault_exit_debugfs()`, `hfi1_dbg_fault_suppress_err()`, `hfi1_dbg_should_fault_tx()`, and `hfi1_dbg_should_fault_rx()`.
- Core decision logic is in `__hfi1_should_fault()`, which checks enable state, direction, optional opcode filter, packet/time skip windows, and `should_fail()`.

## Control Flow

- Per-device initialization allocates `struct fault`, initializes `fault_attr` defaults and filter state, creates a `fault` debugfs directory via `fault_create_debugfs_attr()`, and adds control/stat files.
- Opcode writes parse user input into ranges and update the bitmap.
- RX/TX call sites ask `hfi1_dbg_should_fault_rx()` or `hfi1_dbg_should_fault_tx()`; each delegates to `__hfi1_should_fault()`, emits trace events on a fault, increments per-opcode fault counters, and returns true when the caller should drop/suppress work.
- Teardown removes the debugfs subtree and frees the fault object.

## Dependencies

- Requires Linux fault injection and debugfs infrastructure.
- Includes `debugfs.h`, `fault.h`, and `trace.h`.
- Uses HFI1 opcode counters, receive packet state, RDMA VT QPs, and device conversion helpers.

## Integration Points

- `debugfs.c` calls `hfi1_fault_init_debugfs()` and `hfi1_fault_exit_debugfs()` as part of per-device debugfs lifecycle.
- `driver.c` consults RX fault injection while processing packets and consults suppress-error state while handling receive errors.
- TX paths elsewhere in the driver can call `hfi1_dbg_should_fault_tx()` before sending selected opcodes.

## Risks

- Fault injection changes packet delivery semantics and can hide expected error logs through `suppress_err`; debugging must verify fault state before diagnosing drops.
- `fault_opcodes_read()` assumes at least one opcode bit is set before replacing the trailing comma with newline; an empty bitmap can underflow the size index.
- Skip counters and time windows are mutable without explicit locking, so debugfs updates and packet paths may race in diagnostic builds.
- Opcode arrays are sized for 8-bit opcodes; callers must pass bounded opcode values.

## Test/Build Signals

- Build signal requires `CONFIG_FAULT_INJECTION` and `CONFIG_FAULT_INJECTION_DEBUG_FS` for real code; otherwise `fault.h` supplies no-op stubs.
- Runtime signals include a per-device `fault` debugfs directory, writable `enable`, `direction`, `opcode_mode`, `opcodes`, `skip_pkts`, and `skip_usec` files, trace events on injected faults, and increasing RX/TX fault counters in `fault_stats`.
