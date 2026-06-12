# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/queue/src/queue_access.c

## Purpose
This file implements low-level queue descriptor and element access for remote queues located in SP DMEM, host HMM memory, or unsupported ISP memory.

## Important APIs/data structures
Functions are `ia_css_queue_load()`, `ia_css_queue_store()`, `ia_css_queue_item_load()`, and `ia_css_queue_item_store()`. They operate on `struct ia_css_queue`, `ia_css_circbuf_desc_t`, and `ia_css_circbuf_elem_t`.

## Control flow
For SP queues, descriptor fields are individually loaded/stored with `sp_dmem_load_uint8()`/`sp_dmem_store_uint8()` according to ignore flags, while elements use `sp_dmem_load()`/`sp_dmem_store()`. For host queues, full descriptors/elements are transferred with `hmm_load()`/`hmm_store()`. ISP location returns `-ENOTSUPP`.

## Dependencies
It depends on HMM memory access, SP DMEM access helpers, circular-buffer types, assertion support, and queue location constants.

## Integration points
`queue.c` uses this for all remote queue operations. Event and buffer queues indirectly rely on it when queues are SP-owned or HMM-backed.

## Risks
SP descriptor size zero returns `-EDOM` as a workaround for intermittent zero reads; callers must propagate that to avoid modulo-by-zero. Host loads/stores ignore descriptor flags and transfer whole descriptors, which may not match SP partial-update semantics.

## Test/build signals
Tests should mock SP DMEM/HMM access, verify ignore flags, force zero-size SP descriptor reads, validate element address calculations, and confirm ISP location returns `-ENOTSUPP`.
