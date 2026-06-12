# Research: sources/linux/drivers/dma/dw/regs.h

## Purpose
This header is the register map and core in-memory contract for the Synopsys DesignWare AHB DMA controller driver family. It does not execute logic itself; instead it defines the hardware register layout, bit encodings, descriptor format, and per-channel/per-controller software state that the rest of the DesignWare DMA implementation relies on.

## Important APIs/Data Structures
- `enum dw_dma_fc`, `enum dw_dma_msize`, and `enum idma32_msize` encode transfer-flow and burst-size modes used when programming `CTL_*` and `CFG_*` fields.
- `struct dw_dma_chan_regs`, `struct dw_dma_irq_regs`, and `struct dw_dma_regs` model the MMIO register block for per-channel state, IRQ status/mask/clear registers, software handshaking, and global controller configuration.
- `struct dw_dma_chan` is the driver’s per-channel runtime object. It embeds `struct dma_chan`, the channel lock, active and queued descriptor lists, transfer parameters, and slave configuration state.
- `struct dw_dma` is the controller-level object. It embeds `struct dma_device`, the MMIO base, descriptor pool, tasklet, channel array, and several function pointers for platform-specific channel/device operations.
- `struct dw_lli` and `struct dw_desc` model hardware linked-list items and the driver’s software descriptor wrapper. `dw_desc` joins the hardware-facing LLI with bookkeeping such as list nodes, total length, residue, and `dma_async_tx_descriptor`.
- Inline helpers such as `__dwc_regs()`, `__dw_regs()`, `to_dw_dma_chan()`, `to_dw_dma()`, and register accessor macros (`channel_readl`, `dma_readl`, `channel_set_bit`) are the main API surface consumed by the `.c` files.

## Control Flow
The header supports a standard execution pattern used by DesignWare DMA drivers:
1. A probe path allocates `struct dw_dma`, maps registers, and initializes per-channel `struct dw_dma_chan` objects.
2. Request-preparation code fills `struct dw_desc` and its embedded `struct dw_lli` using the register bit definitions from this file.
3. Submission code programs the MMIO block using the accessor macros and function pointers in `struct dw_dma`.
4. IRQ and tasklet code interpret `RAW/STATUS/MASK/CLEAR` registers and walk `active_list`/`queue` in `struct dw_dma_chan`.

This file is therefore a control-flow dependency rather than a control-flow origin: it shapes how the implementation code can read/write hardware and represent descriptors.

## Dependencies
- Linux DMAEngine core types from `<linux/dmaengine.h>`.
- Generic bit helpers from `<linux/bitops.h>`.
- IRQ-related definitions from `<linux/interrupt.h>`.
- 64-bit non-atomic I/O helpers from `<linux/io-64-nonatomic-hi-lo.h>`.
- DesignWare-private declarations from `"internal.h"`, especially platform-data and slave-configuration types referenced by `struct dw_dma` and `struct dw_dma_chan`.

## Integration Points
- Any DesignWare DMA source file that needs register offsets, field masks, or descriptor layout includes this header.
- The function-pointer slots in `struct dw_dma` are the main integration seam for SoC-specific variants that need custom enable/disable, suspend/resume, block sizing, or device naming behavior.
- `struct dw_desc` integrates directly with the DMAEngine async-tx API via `dma_async_tx_descriptor`.

## Risks
- The `DW_REG` abstraction hides layout differences but assumes consumers use the provided accessors correctly. Direct struct-field assumptions outside these helpers can break on variants with different endianness or address width handling.
- Descriptor correctness depends on composing the many `CTL`/`CFG` bitfields consistently; misuse can create hard-to-debug hardware behavior.
- `struct dw_dma_chan` and `struct dw_dma` expose many mutable fields that rely on external locking discipline; callers must honor the expected lock ownership around queue and active-list manipulation.

## Test/Build Signals
- Build signal is indirect: this header must stay consistent with every DesignWare DMA C file that includes it.
- Compile-time breakage would show up quickly if struct members, enum values, or inline helper signatures drift from implementation expectations.
- Runtime confidence comes from successful DMAEngine registration, descriptor submission, IRQ handling, and residue reporting in the dependent DesignWare driver sources.
