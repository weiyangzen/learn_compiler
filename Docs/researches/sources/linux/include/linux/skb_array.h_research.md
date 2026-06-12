# Research: sources/linux/include/linux/skb_array.h

## Purpose
`skb_array.h` defines a fixed-size FIFO queue for `struct sk_buff *` values. It is a type-safe wrapper around `ptr_ring` intended for networking paths that can know queue size in advance and need variants safe for normal, IRQ, bottom-half, or any context.

## Important APIs/data structures
- `struct skb_array` contains a single `struct ptr_ring ring`.
- Full/empty helpers include lockless internal versions `__skb_array_full()` and `__skb_array_empty()`, plus context-aware wrappers such as `skb_array_full()`, `skb_array_empty_irq()`, `skb_array_empty_bh()`, and `skb_array_empty_any()`.
- Producer helpers include `skb_array_produce()`, `_irq()`, `_bh()`, and `_any()`.
- Consumer helpers include `skb_array_consume()`, `__skb_array_consume()`, batched consume variants, and IRQ/BH/any variants.
- Peek length helpers compute the first skb length including VLAN tag length when present.
- Lifecycle helpers include `skb_array_init()`, `skb_array_unconsume()`, `skb_array_resize()`, `skb_array_resize_multiple_bh()`, and `skb_array_cleanup()`.
- `__skb_array_destroy_skb()` frees dropped skb pointers with `kfree_skb()`.

## Control flow
Callers initialize the array with a fixed size, produce skb pointers into the underlying ptr ring, consume them singly or in batches, optionally peek at the next packet length, and clean up or resize the queue. Resize and cleanup paths pass a destructor so any discarded skb is freed. Unconsume can push a batch back into the ring and also uses the destructor for overflow handling.

## Dependencies
Inside kernel builds, it includes `ptr_ring.h`, `skbuff.h`, and `if_vlan.h`. It depends on ptr-ring locking variants, skb length fields, VLAN tag helpers, allocation hooks, and `kfree_skb()`.

## Integration points
Networking drivers and subsystems can use this wrapper where an skb FIFO is needed but `sk_buff_head` is not ideal. Context-specific variants integrate with hard IRQ and bottom-half locking expectations through ptr-ring APIs.

## Risks
The internal `__skb_array_full()` and `__skb_array_empty()` are only safe under documented conditions; loops using them need a compiler barrier such as `cpu_relax()`, and `__skb_array_empty()` is only safe when the array is never resized. `BUILD_BUG_ON(offsetof(struct skb_array, ring))` in multiple resize requires `ring` to remain the first field. Resize/unconsume cleanup can free skb pointers, so ownership rules must be clear.

## Test/build signals
Build signals include networking users and ptr-ring API compatibility. Runtime tests should cover produce/consume order, full/empty behavior, IRQ/BH variants under correct contexts, batched consume, VLAN-inclusive length peeking, resizing with queued skbs, unconsume overflow destruction, and cleanup freeing all remaining skbs.
