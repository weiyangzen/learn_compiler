# Research: sources/linux/drivers/infiniband/hw/hfi1/fault.h

## Purpose

This header defines the HFI1 fault-injection state and declares the packet fault-injection API, with no-op fallbacks when kernel fault-injection debugfs support is disabled.

## Important APIs/Data Structures

- `struct fault` contains `struct fault_attr`, debugfs directory pointer, per-opcode RX/TX fault counters, packet/time skip settings, opcode bitmap, enable flags, error suppression flag, opcode-mode flag, and direction filter.
- Public APIs include `hfi1_fault_init_debugfs()`, `hfi1_fault_exit_debugfs()`, `hfi1_dbg_should_fault_tx()`, `hfi1_dbg_should_fault_rx()`, and `hfi1_dbg_fault_suppress_err()`.
- Disabled-configuration stubs return no faults, no suppress-error state, and successful initialization.

## Control Flow

The header itself has no runtime flow. When both `CONFIG_FAULT_INJECTION` and `CONFIG_FAULT_INJECTION_DEBUG_FS` are enabled, packet paths call the declared functions implemented in `fault.c`. Otherwise calls compile to lightweight inline stubs.

## Dependencies

- Linux fault injection, dcache/debugfs, bitops, kernel helpers, and RDMA VT types.
- Includes `hfi.h` for HFI1 packet/device types.
- Forward-declares `struct hfi1_ibdev`.

## Integration Points

- Included by `driver.c`, `debugfs.c`, and fault-aware TX/RX code.
- The debugfs lifecycle attaches `struct fault` to `struct hfi1_ibdev`.
- Packet receive and transmit paths use the boolean decision helpers to drop or suppress work under controlled fault tests.

## Risks

- Build configuration changes behavior: in disabled builds, all fault checks silently return false.
- `struct fault` is exposed to implementation code and attached to device state; lifetime must match debugfs registration and teardown.
- Opcode bitmap sizing assumes one-byte opcodes.

## Test/Build Signals

- Build both enabled and disabled fault-injection configurations to verify declarations and stubs.
- Runtime signal in enabled builds is a populated debugfs `fault` tree and observable packet drops when enabled.
