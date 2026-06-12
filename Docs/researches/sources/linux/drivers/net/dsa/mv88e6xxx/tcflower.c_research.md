# Research: sources/linux/drivers/net/dsa/mv88e6xxx/tcflower.c

## Purpose

This file translates a restricted subset of Linux tc flower rules into mv88e6xxx TCAM entries. It supports basic/control/IPv4 match keys and trap actions for hardware offload.

## Important APIs and Data Structures

- `mv88e6xxx_cls_flower_add()` validates and installs a flower rule into TCAM.
- `mv88e6xxx_cls_flower_del()` removes a rule by cookie.
- `mv88e6xxx_flower_teardown()` frees all tracked TCAM entries from the software list.
- `mv88e6xxx_flower_parse_key()` maps flow dissector fields to TCAM frame offsets for EtherType, IP protocol, IPv4 source, and IPv4 destination.
- `struct mv88e6xxx_tcam_key` and `struct mv88e6xxx_tcam_entry` carry parsed key, priority, cookie, and action information.

## Control Flow

Add first verifies TCAM support, parses allowed match keys, locks the chip register interface, rejects duplicate cookies, allocates an entry, copies priority and key fields, translates each action, sets source port vector matching to the ingress port, and calls `mv88e6xxx_tcam_entry_add()`. The only supported action is `FLOW_ACTION_TRAP`, which replaces the destination port vector with the upstream CPU port. Delete locks the chip, looks up by cookie, and deletes the entry if present. Teardown walks the software list and frees entries without programming hardware.

## Dependencies

The file depends on `chip.h`, `tcflower.h`, and `tcam.h`, plus Linux flow dissector/action APIs reached through included kernel networking headers. It uses DSA helpers for upstream CPU port selection and `NL_SET_ERR_MSG_MOD()` for extack diagnostics.

## Integration Points

DSA tc offload callbacks call the add/delete functions. TCAM management is delegated to `tcam.c`. Port setup must enable TCAM matching for relevant ports through `mv88e6xxx_port_enable_tcam()` elsewhere in the driver.

## Risks

The supported match/action subset is narrow; unsupported keys or actions return `-EOPNOTSUPP`. The `ingress` parameter is accepted but not used to distinguish ingress versus egress behavior. Teardown frees software state only, so callers must ensure hardware flush happens elsewhere when needed. Duplicate cookies are rejected while holding the register lock.

## Test and Build Signals

Build with tc flower offload support validates flow API usage. Runtime tests should add and delete trap rules with EtherType, IP protocol, and IPv4 address matches, verify extack messages for unsupported keys/actions, and confirm trapped packets reach the CPU port.
