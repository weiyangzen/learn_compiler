# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_mem.h

## Purpose
`idpf_mem.h` provides the small DMA-memory descriptor used by IDPF control queues and convenience macros for reading and writing mailbox MMIO registers through the adapter mailbox mapping.

## Important APIs/Data Structures
`struct idpf_dma_mem` stores a kernel virtual address (`va`), DMA address (`pa`), and allocation size. Mailbox access macros are `idpf_mbx_wr32()`, `idpf_mbx_rd32()`, `idpf_mbx_wr64()`, and `idpf_mbx_rd64()`, all offsetting from `(adapter)->mbx.vaddr`.

## Control Flow
There is no executable control flow in the header. Callers allocate or free DMA memory through helpers implemented in `idpf_lib.c`, then pass `struct idpf_dma_mem` to control queue code. Mailbox macros expand directly to `writel`, `readl`, `writeq`, and `readq`.

## Dependencies
The header includes `<linux/io.h>` for MMIO accessors and relies on `dma_addr_t` being available through surrounding kernel includes. The mailbox macros require the caller object to expose `mbx.vaddr`, typically `struct idpf_hw`.

## Integration Points
Control queue setup and virtchnl mailbox code use `struct idpf_dma_mem` for descriptor and buffer memory. `idpf_lib.c` implements `idpf_alloc_dma_mem()` and `idpf_free_dma_mem()` using this structure and contiguous DMA attributes. `idpf_main.c` maps the mailbox BAR region that the mailbox macros later access.

## Risks
The macros do not validate that `mbx.vaddr` is mapped or that offsets are within the mapped mailbox window. Callers must enforce ordering and endianness expectations around MMIO access. `idpf_dma_mem` ownership must remain clear because control queue resources can be freed under locks and use forced contiguous DMA allocations.

## Test/Build Signals
Build signals are clean inclusion by control queue and adapter code. Runtime signals include successful mailbox register reads/writes, control queue DMA allocation/free with nonzero `pa` and `va`, no DMA API warnings, and no mailbox access faults during probe, reset, or remove.
