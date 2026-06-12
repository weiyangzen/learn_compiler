# Research: sources/linux/kernel/bpf/dmabuf_iter.c

## Purpose

This file adds BPF iterator support for DMA-BUF objects. It registers the `dmabuf` iterator target for seq-file based BPF iteration and exposes kfuncs that allow BPF programs to create and drive an explicit DMA-BUF iterator.

## Important APIs/data structures

- `struct dmabuf_iter_priv` stores a resumed `struct dma_buf *` reference across seq iterator stop/start boundaries.
- `struct bpf_iter__dmabuf` is the BPF iterator program context containing iterator metadata and the current DMA-BUF pointer.
- `struct bpf_iter_dmabuf` is the opaque BPF-side kfunc iterator state.
- `struct bpf_iter_dmabuf_kern` is the kernel layout stored inside the opaque state.
- Seq operations: `dmabuf_iter_seq_start()`, `dmabuf_iter_seq_next()`, `dmabuf_iter_seq_stop()`, and `dmabuf_iter_seq_show()`.
- Kfuncs: `bpf_iter_dmabuf_new()`, `bpf_iter_dmabuf_next()`, and `bpf_iter_dmabuf_destroy()`.

## Control flow

The seq iterator starts with `dma_buf_iter_begin()` for position zero. For resumed positions, it returns the `dmabuf` saved by `stop()` and clears the saved pointer so ownership moves back into iteration. `next()` advances with `dma_buf_iter_next()` and increments the seq position. `show()` builds `bpf_iter_meta` and `bpf_iter__dmabuf`, retrieves the attached BPF iterator program, and runs it. `stop()` stores the current DMA-BUF pointer in private state so a later `start()` can resume from the same object. Finalization drops any saved reference.

Registration fills `bpf_dmabuf_reg_info`, sets the BTF ID for `struct dma_buf`, and registers target name `"dmabuf"` with `BPF_ITER_RESCHED`.

The explicit kfunc iterator initializes internal state to NULL, advances by beginning or continuing DMA-BUF iteration, returns the current object, and drops the current reference on destroy. Compile-time assertions ensure the kernel state fits the opaque BPF ABI state and has matching alignment.

## Dependencies

The file depends on DMA-BUF iterator helpers (`dma_buf_iter_begin`, `dma_buf_iter_next`, `dma_buf_put`), BPF iterator registration, BTF IDs, seq_file operations, and BPF kfunc definition macros.

## Integration points

The seq-file path integrates with BPF iterator file descriptors targeting `"dmabuf"`. The kfunc path integrates with BPF programs that use opaque iterator state and call `new/next/destroy` directly. BTF ties the exposed context pointer to `struct dma_buf`.

## Risks

Iterator lifetime is reference-count sensitive: a saved `dmabuf` must be dropped if iteration is not resumed. The kfunc iterator requires callers to eventually call destroy after successful initialization. The opaque ABI uses a fixed one-`u64` storage area, so future expansion would need ABI care.

## Test/build signals

Build coverage requires DMA-BUF and BPF iterator support plus BTF generation for `struct dma_buf`. Runtime tests should cover empty and nonempty DMA-BUF lists, seq iteration pause/resume, iterator finalization without resume, BPF program invocation at show and stop/end, kfunc new/next/destroy sequencing, and repeated `next()` until NULL.
