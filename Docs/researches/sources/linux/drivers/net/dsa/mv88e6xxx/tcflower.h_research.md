# Research: sources/linux/drivers/net/dsa/mv88e6xxx/tcflower.h

## Purpose

This header declares mv88e6xxx tc flower offload entry points for adding, deleting, and tearing down TCAM-backed flower rules.

## Important APIs and Data Structures

- `mv88e6xxx_cls_flower_add()` installs a `struct flow_cls_offload` rule for a DSA switch port.
- `mv88e6xxx_cls_flower_del()` removes a flower rule by cookie.
- `mv88e6xxx_flower_teardown()` frees tracked TCAM flower entries for a chip.

## Control Flow

The header has no runtime flow. It provides prototypes implemented by `tcflower.c`.

## Dependencies

The declarations rely on `struct dsa_switch`, `struct flow_cls_offload`, and `struct mv88e6xxx_chip` being visible through including contexts.

## Integration Points

DSA switch operation callbacks include this header to connect tc flower offload requests to the mv88e6xxx TCAM implementation.

## Risks

Prototype drift with `tcflower.c` causes compile failures. Since the header does not include all dependent type headers directly, include order from users matters.

## Test and Build Signals

Compilation of DSA tc offload paths validates the declarations. Runtime validation is covered by the add/delete behavior in `tcflower.c`.
