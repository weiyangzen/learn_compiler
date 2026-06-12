# Research: sources/linux/drivers/input/rmi4/rmi_smbus.c

## Purpose
Implements the SMBus transport for Synaptics RMI4 devices, especially touchpads using the SMBus v2/v3 mapping-table protocol. It maps RMI 16-bit register ranges to SMBus command codes and registers the generic RMI transport.

## Important APIs/Data Structures
`struct mapping_table_entry` mirrors a device mapping-table entry with RMI address, read count, and flags. `struct rmi_smb_xport` wraps the transport, I2C client, page/mapping mutexes, rotating table index, and cached mapping entries. `rmi_smb_ops` provides `read_block`, `write_block`, and `reset`.

## Control Flow
Probe requires platform data, SMBus block-read and host-notify functionality, and an IRQ. It allocates state, initializes mutexes and transport fields, enables SMBus mode by reading the protocol version, and registers the transport. Reads and writes split transfers into 32-byte chunks, obtain or program a mapping-table command code, then use SMBus block data operations. Reset clears the cached mapping table and re-enables SMBus mode without issuing an RMI reset command. System resume resets SMBus state, calls `rmi_reset()`, and resumes the RMI driver.

## Dependencies
Depends on Linux I2C/SMBus APIs, interrupt/PM infrastructure, RMI transport registration, RMI reset/suspend/resume helpers, and platform data supplied by the PS/2/SMBus integration path.

## Integration Points
The `i2c_driver` named `rmi4_smbus` exposes `proto_name = "smb"`. The mapping-table protocol lets the RMI core perform arbitrary register reads/writes within SMBus block limits. Reset behavior is coordinated with PS/2 reset expectations to avoid races.

## Risks
Mapping-table cache correctness is central; stale or conflicting entries can route SMBus command codes to wrong RMI addresses. The write loop computes `block_len` from the original `len` rather than remaining `cur_len` in this snapshot, which is suspicious for multi-block writes. Resume ignores the return from `rmi_smb_reset()` and returns 0 after logging resume failures.

## Test/Build Signals
Build signals include `module_i2c_driver(rmi_smb_driver)` and required SMBus functionality checks. Runtime tests should cover v2/v3 protocol activation, mapping-table reuse/rotation, multi-block read/write splitting, reset/resume state clearing, and missing platform data or IRQ rejection.
