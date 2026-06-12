# Research: sources/linux/include/linux/qed/qed_chain.h

## Purpose
`qed_chain.h` implements the common ring/chain abstraction used by QED queues. It supports single-page, next-pointer, and PBL-backed chains with 16-bit or 32-bit producer/consumer accounting and inline helpers for fastpath produce/consume operations.

## Important APIs/Data Structures
- Modes: `enum qed_chain_mode`, `enum qed_chain_use_mode`, and `enum qed_chain_cnt_type`.
- Core state: `struct qed_chain`, including producer/consumer element pointers, PBL address table, page counters, capacity, element sizing, and slowpath allocation metadata.
- Initialization input: `struct qed_chain_init_params`.
- Sizing macros: `ELEMS_PER_PAGE`, `UNUSABLE_ELEMS_PER_PAGE`, `USABLE_ELEMS_PER_PAGE`, and `QED_CHAIN_PAGE_CNT`.
- Inline operations: `qed_chain_produce`, `qed_chain_consume`, `qed_chain_return_produced`, `qed_chain_recycle_consumed`, `qed_chain_reset`, `qed_chain_set_prod`, `qed_chain_get_elem_left`, `qed_chain_get_last_elem`, and `qed_chain_pbl_zero_mem`.

## Control Flow
For producer-owned chains, callers check remaining capacity, call `qed_chain_produce()` to obtain the next element, fill it, and later call `qed_chain_return_produced()` as firmware consumes entries. For consumer-owned chains, callers call `qed_chain_consume()` for firmware-written entries and `qed_chain_recycle_consumed()` to return buffers. Page transitions are handled by `qed_chain_advance_page()` based on chain mode.

## Dependencies
It includes Linux types, byteorder, kernel/list/sizes/slab headers, and `common_hsi.h` for `struct regpair` and shared definitions. Allocation/free implementations are not in this header; `qed_common_ops.chain_alloc` and `chain_free` expose them publicly.

## Integration Points
- Used by queue implementations behind Ethernet, storage, LL2, RDMA, and slowpath rings.
- `qed_if.h` exposes common allocation/free operations for chains.
- Descriptor definitions in protocol HSI headers determine `elem_size` and page utilization for each chain.

## Risks
- The helper code assumes element-per-page masks and page accounting are coherent; non-power-of-two values can break `qed_chain_set_prod()` assumptions.
- Callers are responsible for checking capacity before producing; the inline helper does not enforce room.
- 16-bit versus 32-bit index mode must match configured chain size or wrap behavior becomes incorrect.
- Next-pointer mode reserves unusable elements at page ends; ignoring `usable_per_page` causes descriptor overwrite.

## Test/Build Signals
- Compile coverage of all inlines is important because most behavior lives in this header.
- Unit-style tests should cover each mode, U16/U32 accounting, wraparound, reset for consume-start-full chains, PBL page transitions, and last-element lookup.
- Runtime datapath stability across RX/TX/storage queues is the strongest integration signal.
