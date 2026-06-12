# Research: sources/linux/lib/kfifo.c

## Purpose
This file implements the generic kernel FIFO backend used by the public `kfifo` API. It supports fixed-size element FIFOs, record-length-prefixed FIFOs, user-copy helpers, and DMA scatterlist preparation.

## Important APIs and Data Structures
- Allocation/init: `__kfifo_alloc_node()`, `__kfifo_free()`, and `__kfifo_init()`.
- Basic data movement: `__kfifo_in()`, `__kfifo_out_peek()`, `__kfifo_out_linear()`, and `__kfifo_out()`.
- User-copy APIs: `__kfifo_from_user()` and `__kfifo_to_user()`.
- DMA APIs: `__kfifo_dma_in_prepare()` and `__kfifo_dma_out_prepare()`.
- Record FIFO APIs: `__kfifo_max_r()`, `__kfifo_len_r()`, `__kfifo_in_r()`, `__kfifo_out_peek_r()`, `__kfifo_out_linear_r()`, `__kfifo_out_r()`, `__kfifo_skip_r()`, user-copy record helpers, and DMA record helpers.
- Core state lives in `struct __kfifo`: `in`, `out`, `mask`, `esize`, and `data`.

## Control Flow
Allocation rounds sizes to powers of two so wraparound indexing can use `mask`. Input computes unused space, copies up to the wrap point and then from the beginning, issues a write memory barrier, and advances `in`. Output mirrors this with `out`, with peek variants leaving `out` unchanged. User-copy helpers perform the same split copy against userspace and report partial failure with `-EFAULT`. DMA preparation builds one or two scatterlist entries covering the linear portions of the ring. Record variants store and read a one- or two-byte length header before each payload.

## Dependencies
The file depends on DMA mapping, scatterlist, slab allocation, log2 power-of-two helpers, user access, error codes, and exported symbols. Memory ordering uses `smp_wmb()` around producer/consumer index updates.

## Integration Points
Subsystems use the public macro API in `<linux/kfifo.h>`, which maps typed FIFO operations to these internal exported helpers. DMA-capable drivers use the scatterlist preparation helpers to transfer directly into or out of FIFO storage and then finish record writes with the record finish helper.

## Risks
The implementation assumes the caller follows the locking rules documented by the public kfifo API; this file does not serialize concurrent producers or consumers. Element size scaling must be correct or copied byte counts and reported element counts diverge. Record FIFOs are limited by the header size maximum, and record DMA paths require explicit finish calls to publish data.

## Test/Build Signals
Build coverage is broad through `CONFIG_KFIFO` users and exported symbols. Runtime signals include wraparound behavior, partial user-copy error paths, scatterlist entry counts, and memory-ordering-sensitive producer/consumer tests. No local tests are defined in this file.
