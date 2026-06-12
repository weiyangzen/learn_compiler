# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_cldma.c

## Purpose
Provides low-level register operations for the T7xx CLDMA hardware block. It configures address modes, start addresses, queue start/resume/stop commands, interrupt masks/status clearing, reset sequencing, and busy wakeup.

## Important APIs/Data Structures
Exports CLDMA hardware helpers declared in `t7xx_cldma.h`, including `t7xx_cldma_hw_init`, `t7xx_cldma_hw_restore`, `t7xx_cldma_hw_start`, `t7xx_cldma_hw_start_queue`, `t7xx_cldma_hw_resume_queue`, `t7xx_cldma_hw_stop`, `t7xx_cldma_hw_stop_all_qs`, `t7xx_cldma_hw_set_start_addr`, interrupt enable/disable and done helpers, `t7xx_cldma_hw_int_status`, `t7xx_cldma_hw_queue_status`, `t7xx_cldma_hw_reset`, `t7xx_cldma_clear_ip_busy`, and `t7xx_cldma_tx_addr_is_set`. The key state is `struct t7xx_cldma_hw`.

## Control Flow
Initialization reads and modifies UL/DL config registers for the requested address mode, enables DL last-update behavior, disables memory checks, clears interrupt masks, and configures busy masks. Queue operations select AP AO or PDN base registers by TX/RX direction and write bitmasks. Interrupt helpers read status registers, mask selected bits, write them back to clear, and perform readbacks. Reset toggles infrastructure reset set/clear bits with microsecond delays.

## Dependencies
Depends on MMIO helpers, 64-bit low/high IO accessors, register offsets and bit masks from `t7xx_cldma.h`, and the T7xx PCI register mapping created by higher-level HIF code.

## Integration Points
Called by `t7xx_hif_cldma.c` for control-plane queue lifecycle, interrupt handling, suspend/resume restore, and TX start/resume.

## Risks
These helpers directly program hardware registers; wrong base selection or bit masks can stop modem control traffic. Queue status and address checks assume the PCIe link and register mapping are valid. Interrupt clear semantics rely on write-one-to-clear behavior and readback ordering.

## Test/Build Signals
Builds as part of `mtk_t7xx`. Hardware tests should validate CLDMA reset, queue start/stop, TX/RX interrupt enable/disable, suspend/resume restore, and 36/40/64-bit address modes. Runtime errors surface mostly in higher-level HIF logs rather than this register layer.
