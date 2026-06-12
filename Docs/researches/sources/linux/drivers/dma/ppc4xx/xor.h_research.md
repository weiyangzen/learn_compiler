# Research: sources/linux/drivers/dma/ppc4xx/xor.h

## Purpose
`xor.h` defines the PPC440SPe XOR accelerator's command-block layout, MMIO register map, and control/status bitfields. It supplies the hardware contract for XOR and DMA2/Biskup PQ paths used by `adma.c`.

## Important APIs and Data Structures
- `struct xor_cb`: packed hardware command block containing control, byte count, status, target/link addresses, and up to 16 operand addresses.
- `struct xor_regs`: MMIO register map for the XOR engine, including operand address registers, current command block pointers, control/reset registers, interrupt enable, and status.
- Macros such as `XOR_CBCR_LNK_BIT`, `XOR_CBCR_CBCE_BIT`, `XOR_SR_XCP_BIT`, `XOR_CRSR_XAE_BIT`, and `XOR_IE_*` define the core state machine for linked-list processing, completion interrupts, and error handling.
- `XOR_MAX_OPS` establishes the maximum operand fan-in for XOR/PQ descriptors and directly influences slot-count calculations in the implementation.

## Control Flow
- This header is declarative, but its constants shape major control-flow branches in `adma.c`.
- `XOR_CBCR_*` bits determine whether descriptors link to successors, target memory, and raise completion interrupts.
- `XOR_SR_XCP_BIT` is used as the primary busy/idle signal when appending work or deciding whether cleanup can advance.
- `XOR_CRSR_*` bits govern reset, enable, and refetch behavior when the software chain is extended after the engine has already started.

## Dependencies
- Depends only on `<linux/types.h>`.
- Is included through `adma.h` and consumed exclusively by the PPC4xx ADMA implementation in this work item.
- Uses packed structs and big-endian register assumptions that align with the PPC440SPe hardware interface.

## Integration Points
- Supplies the command-block type used for pure XOR operations and DMA2-based PQ/RXOR construction.
- Enables the implementation to distinguish DMA FIFO engines from the XOR linked-list engine while still using one unified software descriptor type.
- Interrupt-enable and status bits integrate directly with `ppc440spe_adma_setup_irqs()`, `ppc440spe_adma_device_clear_eot_status()`, and XOR chain-refetch logic.

## Risks
- Packed hardware structs are sensitive to compiler layout assumptions; accidental changes would break descriptor DMA.
- The same operand slots are reused for direct XOR and cued RXOR/PQ semantics, so the meaning of `ops[].h` changes depending on higher-level flag state.
- Incorrect use of refetch or link bits can strand queued descriptors because the XOR engine is fundamentally linked-list-driven, not FIFO-driven.

## Test and Build Signals
- Build signal is indirect through `adma.c`, which instantiates `struct xor_cb`, maps `struct xor_regs`, and writes the defined control/status bits.
- Runtime validation is visible in XOR busy detection, linked-list startup, and interrupt-driven completion/refetch behavior.
- No standalone tests live in this header; correctness is exercised through the PPC4xx ADMA driver's XOR and PQ submission paths.
