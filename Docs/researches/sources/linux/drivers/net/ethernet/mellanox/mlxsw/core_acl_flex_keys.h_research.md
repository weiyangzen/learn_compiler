# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.h

## Purpose

This header defines the generic ACL flexible-key vocabulary and API. It names all match elements understood by the mlxsw ACL key layer, describes generic element storage, describes hardware key block layouts, provides element-usage bitmap helpers, and declares key-info/value/encode functions implemented by `core_acl_flex_keys.c`.

## Important APIs/Data Structures

- `enum mlxsw_afk_element` lists matchable fields such as system port, MAC address chunks, EtherType, IP protocol, IPv4/IPv6 address chunks, L4 ports, VLAN fields, TCP flags, TTL, ECN, DSCP, virtual router fields, FDB miss, and L4 port range.
- `enum mlxsw_afk_element_type` distinguishes U32 bitfield elements from byte-buffer elements.
- `struct mlxsw_afk_element_info` describes generic scratchpad geometry for one element.
- `struct mlxsw_afk_element_inst` describes where an element appears inside an actual hardware key block, including optional U32 key diff and size-check override.
- `struct mlxsw_afk_block` describes one hardware key block: block encoding, element instances, instance count, and high-entropy preference.
- `struct mlxsw_afk_element_usage` wraps a bitmap and inline helpers for add, zero, fill, subset checks, and iteration.
- `struct mlxsw_afk_ops` supplies the available block catalog and backend callbacks for encoding and clearing blocks.
- `struct mlxsw_afk_element_values` stores the usage bitmap plus internal key/mask scratchpad buffers.

## Control Flow

- Backend code defines arrays of `mlxsw_afk_element_inst`, wraps them in `mlxsw_afk_block` definitions, and passes a `mlxsw_afk_ops` catalog to `mlxsw_afk_create()`.
- Match parsing code builds an `mlxsw_afk_element_usage` or fills `mlxsw_afk_element_values`, then asks for `mlxsw_afk_key_info_get()`.
- Table programming code reads selected block encodings/count, encodes key/mask values through `mlxsw_afk_encode()`, and later releases key-info with `mlxsw_afk_key_info_put()`.
- Clearing a block range uses `mlxsw_afk_clear()` so backend code can zero the correct output layout.

## Dependencies

- Kernel headers: `linux/types.h` and `linux/bitmap.h`.
- Local dependency: `item.h`, whose `struct mlxsw_item` is embedded in element info and instances.
- Implementation dependency: `core_acl_flex_keys.c` provides the object cache, picker, and encoder.

## Integration Points

- Spectrum key definition files consume the macros `MLXSW_AFK_ELEMENT_INST_*()` and `MLXSW_AFK_BLOCK*()` to describe concrete block layouts.
- ACL rule parsing code uses `mlxsw_afk_values_add_u32()` and `mlxsw_afk_values_add_buf()` to add values only when masks are nonzero.
- Hardware programming code consumes block encodings and output key/mask buffers produced by the backend `encode_block()` callback.

## Risks

- Element enum ordering is part of bitmap layout and table indexing; adding or reordering values affects cached usage, storage arrays, and backend block definitions.
- The generic scratchpad size is fixed at `MLXSW_AFK_ELEMENT_STORAGE_SIZE`; new elements must fit and the implementation comment requires increasing it when needed.
- Buffer element lengths must match the declared storage geometry exactly or the implementation warns and skips.
- `mlxsw_afk_element_usage_subset()` treats its first argument as the small set and second as the big set; reversing arguments changes semantics.
- High-entropy block ordering affects hardware key construction and should be used consistently by backend definitions.

## Test/Build Signals

- Build signal: all backend block definitions compile through the macros and `struct mlxsw_item` initializers.
- Runtime creation signal: `mlxsw_afk_create()` warns if block instances disagree with generic element metadata.
- Match signal: adding values with zero masks should not set usage bits, while nonzero masks should drive block selection.
- Encoding signal: block count and block encodings should match expected hardware profiles for representative IPv4, IPv6, L2, VLAN, and port-range match sets.
