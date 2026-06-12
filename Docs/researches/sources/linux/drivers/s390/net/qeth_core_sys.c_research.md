# Research: sources/linux/drivers/s390/net/qeth_core_sys.c

## Purpose
This file defines the core qeth device sysfs surface shared by the layer 2 and layer 3 qeth disciplines. It exposes card state, CHPID, netdevice name, adapter type, input buffer configuration, recovery trigger, layer selection, isolation mode, hardware trap controls, switch attributes, and blocking-time parameters.

## Important APIs/Data Structures
- `qeth_dev_groups[]` is the exported attribute group list consumed by qeth device registration.
- Attribute groups are split into the base group, extended group, and nested `blkt` group.
- Store handlers use `struct qeth_card` from `dev_get_drvdata(dev)` and update fields under `card->conf_mutex` or `card->discipline_mutex`.
- Key device attributes include `state`, `chpid`, `if_name`, `card_type`, `buffer_count`, `recover`, `inbuf_size`, `portno`, `priority_queueing`, `layer2`, `isolation`, `hw_trap`, `switch_attrs`, and `blkt/{total,inter,inter_jumbo}`.

## Control Flow
Read handlers format cached card state through `sysfs_emit()` and `sysfs_emit_at()`. Write handlers parse user input with kernel helpers such as `kstrtouint()` and `kstrtobool()`, validate against card type and current state, then either update cached options or call qeth hardware command helpers. Configuration that affects device setup, such as `portno`, priority queueing, buffer count, layer switching, and blocking timers, is rejected unless the card is down. Online-capable operations such as recovery, isolation, hardware traps, and switch queries first check whether hardware is reachable.

## Dependencies
The file depends on qeth core types and helpers declared through `qeth_core.h`, including `struct qeth_card`, card state constants, card type predicates, buffer pool resizing, discipline setup/removal, recovery scheduling, adapter parameter commands, switch queries, and diagnostic trap commands. It also uses Linux sysfs, device, netdevice, list, rwsem, and EBCDIC conversion headers.

## Integration Points
`qeth_dev_groups[]` is the primary integration point with the ccwgroup/device model. The `layer2` attribute coordinates with the discipline layer by cloning the netdevice, removing the current discipline, and installing the selected L2 or L3 discipline. The `priority_queueing` and `buffer_count` attributes affect QDIO setup. The `isolation`, `switch_attrs`, and `hw_trap` attributes integrate with adapter parameter and diagnostic command paths. The `recover` attribute is a user-facing trigger for qeth recovery.

## Risks
Several store handlers are state-sensitive; accepting changes while online could desynchronize cached options from QDIO or hardware state, so the down-state checks are important. Layer switching replaces the netdevice, so failures around clone/setup/remove must leave a valid discipline and device pointer. Hardware-facing attributes must handle unreachable cards without pretending the hardware state changed. The `priority_queueing` parser contains many string-specific modes, so new modes need careful compatibility handling.

## Test/Build Signals
Build coverage requires this file to compile into the qeth core sysfs path with `qeth_core.h` definitions available. Runtime signals are sysfs read/write behavior under the qeth device, including expected `-EPERM`, `-EINVAL`, or `-EOPNOTSUPP` returns for invalid state or unsupported hardware. Useful integration checks include changing offline-only attributes while down, rejecting them while online, triggering `recover`, querying `switch_attrs`, and confirming the `blkt` group appears with its three files.
