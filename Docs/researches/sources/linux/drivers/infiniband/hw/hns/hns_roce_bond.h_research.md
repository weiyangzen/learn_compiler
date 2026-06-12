# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_bond.h

## Purpose
This header defines the public and shared private interface for HNS RoCE bonding support. It captures bond group limits, state enums, per-function metadata, per-bus bond state, and lifecycle function prototypes.

## Important APIs/Data Structures
- `ROCE_BOND_FUNC_MAX` limits a bond to four PCI functions; `ROCE_BOND_NUM_MAX` allows two bond groups per bus.
- `enum hns_roce_bond_state` models not attached, not bonded, active bonded, slave-count change, and slave-state change phases.
- `enum hns_roce_bond_cmd_type` names hardware operations: set, change, and clear bond.
- `struct hns_roce_func_info` stores the netdev and HNS3 handle for one bond-capable function.
- `struct hns_roce_bond_group` stores upper netdev, main RoCE device, active/slave maps, bond ID, bus number, LAG mode/hash metadata, mutex, notifier, and delayed work.
- `struct hns_roce_die_info` groups bond IDs and bond groups per PCI bus and tracks suspend nesting.

## Control Flow
The header itself is declarative. Its structures are manipulated by `hns_roce_bond.c`: notifier callbacks update `hns_roce_bond_group`, delayed work performs transitions, and suspend/resume operations gate notifier registration through `hns_roce_die_info`.

## Dependencies
It includes `linux/netdevice.h` and `net/bonding.h` for netdev, notifier, delayed work, LAG mode, and hash types. It forward-depends on `struct hns_roce_dev` through function prototypes and uses `struct hnae3_handle` from the HNS3 integration visible through included kernel/HNS headers.

## Integration Points
The functions declared here are called by HNS RoCE device setup/teardown and reset paths. Hardware v2 code also consumes `struct hns_roce_bond_group` and `enum hns_roce_bond_cmd_type` when issuing firmware bond commands.

## Risks
The limits are fixed constants; hardware or firmware support for more functions/groups would require coordinated updates. State enum values are shared with the implementation's state machine, so adding states without handling them in delayed work can silently leave events unprocessed.

## Test/Build Signals
Compilation verifies that netdevice and bonding types are available. Runtime validation is indirect through `hns_roce_bond.c` tests: notifier registration, state transitions, bond command submission, and cleanup of all allocated bond groups.
