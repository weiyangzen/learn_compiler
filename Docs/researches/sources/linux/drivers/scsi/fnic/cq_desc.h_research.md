# Research: sources/linux/drivers/scsi/fnic/cq_desc.h

## Purpose

`cq_desc.h` defines the common 16-byte completion queue descriptor layout and decoder used by the fnic/vNIC code. It identifies completion descriptor types and provides a memory-order-aware helper to extract descriptor type, color, queue number, and completed index from little-endian hardware fields.

## Important APIs/Data Structures

- `enum cq_desc_types` defines completion classes for Ethernet work queue, descriptor copy, exchange work queue, Ethernet receive queue, and FCP receive queue.
- `struct cq_desc` contains `completed_index`, `q_number`, an 11-byte type-specific area, and a combined `type_color` byte.
- Bit constants define masks and shifts for descriptor type, color, queue number, and completed index.
- `cq_desc_dec()` is the inline decoder that returns the color bit first, executes `rmb()`, then decodes type and little-endian fields.

## Control Flow

Consumers pass a hardware-populated descriptor to `cq_desc_dec()`. The helper reads `type_color`, extracts the color bit, performs a read memory barrier because hardware writes the color byte last, and then reads the remaining descriptor fields. This prevents software from observing a new color bit with stale queue/index/type data.

## Dependencies

The header depends on kernel integer types, little-endian conversion helpers, and the read memory barrier primitive. It is meant for fnic/vNIC completion queue consumers.

## Integration Points

- Included by fnic completion queue handling code that must interpret hardware completions.
- The descriptor type enum coordinates with producer/consumer queue implementations listed in the fnic Makefile, such as vNIC CQ, WQ, RQ, and FCP paths.
- The color bit supports ring wrap detection in completion queue consumers.

## Risks

- The field name `type_specfic` is misspelled in the ABI structure; changing it would be source churn and could break users even though layout is unchanged.
- Removing or moving the `rmb()` could create rare stale-read bugs on weakly ordered CPUs.
- Mask widths assume hardware descriptor encoding: 4-bit type, 1-bit color, 10-bit queue number, and 12-bit completed index.
- Callers must pass valid non-NULL output pointers; the helper does not validate arguments.

## Test/Build Signals

- Build tests should include all fnic consumers to catch enum/field/mask usage.
- Unit-style validation can feed synthetic descriptors and verify decoded type/color/queue/index, including high bits masked off.
- Hardware/runtime validation should confirm completion rings advance correctly across color-bit wraps without stale descriptor data.
