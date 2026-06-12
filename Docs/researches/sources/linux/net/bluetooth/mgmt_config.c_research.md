# Research: sources/linux/net/bluetooth/mgmt_config.c

## Purpose
`mgmt_config.c` implements Bluetooth management commands for reading and setting default controller configuration. It serializes selected `struct hci_dev` policy fields into mgmt TLV responses and applies validated TLV updates back into the controller object.

## Important APIs/Data Structures
- `read_def_system_config()` builds a packed `mgmt_rp_read_def_system_config` response containing page scan, inquiry scan, BR/EDR timeout, sniff, LE advertising, LE scan, LE connection, advertisement monitor, and idle timeout defaults.
- `set_def_system_config()` parses a caller-supplied stream of `struct mgmt_tlv` entries and writes supported TLV values into `hdev`.
- `read_def_runtime_config()` currently returns an empty successful response.
- `set_def_runtime_config()` currently rejects runtime config with `MGMT_STATUS_INVALID_PARAMS`.
- Local macros `HDEV_PARAM_U16/U32/U8`, `TLV_SET_*`, and `TLV_GET_*` define the packed response layout and endian conversion behavior.

## Control Flow
Read flow is direct: allocate a stack response struct initialized from `hdev`, convert values to little endian, then call `mgmt_cmd_complete()` for `MGMT_OP_READ_DEF_SYSTEM_CONFIG`. Set flow is intentionally two-pass: first validate that every TLV has enough bytes and, for known parameter types, the exact expected length; then rewind and apply the values. Unknown TLV types are warned and skipped rather than rejected. `def_le_autoconnect_timeout` is converted between jiffies and milliseconds at the mgmt boundary.

## Dependencies
The file depends on Bluetooth core definitions from `bluetooth.h`, `hci_core.h`, and `mgmt.h`. It uses `mgmt_cmd_complete()` and `mgmt_cmd_status()` from `mgmt_util.c`. The field names it reads and writes are members of `struct hci_dev`, so this file is tightly coupled to HCI device policy defaults.

## Integration Points
These handlers are intended to be registered by the main management command dispatch layer in `mgmt.c`. They expose the default system configuration over the mgmt control channel and therefore affect userspace tools that configure controller defaults before normal Bluetooth operation.

## Risks
The TLV parser performs raw casts into `struct mgmt_tlv` payload storage; malformed lengths are checked before access, but alignment assumptions depend on packed mgmt layouts. Unknown parameters are ignored after a warning, which provides forward tolerance but can hide userspace mistakes. This snapshot also has suspicious switch labels such as `0x00012` through `0x00020`, and `set_def_runtime_config()` reports `MGMT_OP_SET_DEF_SYSTEM_CONFIG` rather than the runtime opcode; both are worth checking in a real build or review.

## Test/Build Signals
Coverage should include mgmt command tests for exact TLV lengths, truncated TLVs, unknown TLVs, endian conversion, and jiffies/milliseconds conversion. A kernel build should catch syntax or enum/opcode mismatches, while runtime validation needs mgmt socket tests that compare readback after set.
