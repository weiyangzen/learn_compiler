# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.c

## Purpose
`amdgpu_ih.c` implements common Interrupt Handler ring allocation, teardown, software injection, processing, timestamp checkpoint waits, interrupt-vector decoding, and ring naming.

## Important APIs/Data Structures
- `amdgpu_ih_ring_init` allocates an IH ring either with `dma_alloc_coherent` bus addresses or an AMDGPU kernel BO plus writeback slots.
- `amdgpu_ih_ring_fini` frees the corresponding ring and shadow pointer resources.
- `amdgpu_ih_ring_write` writes IV dwords into a software ring and advances the write pointer if no overflow occurs.
- `amdgpu_ih_wait_on_checkpoint_process_ts` waits until interrupts up to a checkpoint timestamp are processed.
- `amdgpu_ih_process` drains pending IVs and dispatches them through `amdgpu_irq_dispatch`.
- `amdgpu_ih_decode_iv_helper` and `amdgpu_ih_decode_iv_ts_helper` parse 32-byte IV records.
- `amdgpu_ih_ring_name` maps known IH ring pointers to names.

## Control Flow
Initialization rounds the requested ring size up to a power-of-two dword size and sets pointer masks. Bus-address rings allocate one coherent block with ring plus WPTR/RPTR shadows at the end; non-bus-address rings allocate writeback slots and a GTT kernel BO. Processing reads WPTR through ASIC callbacks, uses memory barriers to order ring data, dispatches up to `AMDGPU_IH_MAX_NUM_IVS` per pass, updates RPTR unless overflow is active, wakes checkpoint waiters, and restarts if WPTR changed. In SR-IOV runtime overflow, it schedules FLR recovery work.

## Dependencies
The file includes DMA mapping, `amdgpu.h`, `amdgpu_ih.h`, and `amdgpu_reset.h`. It depends on AMDGPU BO allocation, writeback slots, IRQ dispatch/delegation infrastructure, IH function callbacks for WPTR/RPTR access, reset domain scheduling, endian helpers, wait queues, and DMA coherent memory.

## Integration Points
ASIC interrupt blocks provide `amdgpu_ih_funcs`. RAS, VM faults, retry CAM delegation, and general IRQ sources are dispatched from IH processing. GMC fault filtering uses IH timestamps. Reset logic integrates through overflow handling and shutdown checks.

## Risks
Ring pointer units are bytes while ring storage is dwords, so shifts and masks must be preserved. Writeback-slot freeing in the BO path depends on addresses derived from the ring GPU address; mistakes can free wrong slots. Processing too many IVs at once is bounded, so restart logic is required for high interrupt load. Overflow handling differs for retry CAM and SR-IOV runtime.

## Test/Build Signals
Runtime signals include interrupt delivery, no IH overflow warnings, checkpoint wait completion, correct decoded IV fields, and reset work scheduling on overflow in SR-IOV runtime. Build signals include IH callback table compatibility and DMA/BO allocation support.
