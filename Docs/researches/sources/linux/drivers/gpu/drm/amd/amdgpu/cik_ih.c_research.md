# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik_ih.c

## Purpose
`cik_ih.c` implements the CIK interrupt handler IP block. It configures the hardware interrupt ring buffer, decodes interrupt vectors, exposes IH ring callbacks, and registers lifecycle operations for the AMDGPU IP framework.

## Important APIs/data structures
The exported object is `cik_ih_ip_block`. Internal callback tables are `cik_ih_ip_funcs` and `cik_ih_funcs`. Important functions include interrupt enable/disable, `cik_ih_irq_init`, `cik_ih_get_wptr`, `cik_ih_decode_iv`, `cik_ih_set_rptr`, lifecycle hooks, idle/wait/reset helpers, and `cik_ih_set_interrupt_funcs`. The main data structures are `struct amdgpu_ih_ring`, `struct amdgpu_iv_entry`, and `struct amdgpu_device` interrupt state.

## Control flow
Early init adds the IRQ domain and installs IH callback functions. Software init allocates the hardware IH ring and software IH ring, then initializes IRQ software state. Hardware init disables interrupts, programs dummy-page and ring-base registers, enables writeback for the write pointer, resets ring pointers, configures `IH_CNTL`, enables PCI bus mastering, and turns interrupts on. The get-wptr callback reads writeback memory, handles overflow by advancing the read pointer near the last not-overwritten vector, clears the overflow bit, and masks the pointer. The decode callback reads four dwords from the ring, fills legacy client/source/ring/VMID/PASID fields, and advances `rptr` by 16 bytes.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_ih.h`, `cikd.h`, Linux PCI support, and CIK BIF/OSS register definition headers. It uses AMDGPU IRQ domain setup and IH ring allocation APIs.

## Integration points
The CIK common IP registration adds `cik_ih_ip_block`, making this block the interrupt dispatch backend for later IP blocks such as SDMA. Other interrupt sources rely on the decoded `amdgpu_iv_entry` fields and the ring pointer callbacks installed into `adev->irq.ih_funcs`.

## Risks
The hardware ring uses byte-based pointers while ring memory is read as dwords; pointer masking and advancement must stay aligned to 16-byte IV entries. Overflow recovery intentionally skips to `(wptr + 16) & ptr_mask`, which can lose interrupts but aims to recover parsing. MSI configuration affects `RPTR_REARM`; incorrect MSI state can hurt interrupt delivery. Soft reset only resets IH when `SRBM_STATUS__IH_BUSY_MASK` is set.

## Test/build signals
Build signals include availability of IH register macros and AMDGPU IRQ APIs. Runtime signals include successful IRQ domain creation, IH ring allocation, interrupt delivery after `cik_ih_irq_init`, warning logs for ring overflow, `-ETIMEDOUT` from idle waits, and correct decoding of SDMA trap and illegal-instruction interrupts consumed by `cik_sdma.c`.
