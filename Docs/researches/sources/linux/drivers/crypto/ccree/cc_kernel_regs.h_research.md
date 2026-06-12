# Research: sources/linux/drivers/crypto/ccree/cc_kernel_regs.h

## Purpose
This header defines descriptor-queue and AXI-monitor register metadata for the CryptoCell kernel-facing block. It supplies the offset/bitfield definitions that `cc_hw_queue_defs.h` turns into descriptor masks and that `cc_request_mgr.c` uses to read completion counters and queue state.

## Important APIs/Data Structures
- Descriptor block registers:
  - `CC_DSCRPTR_COMPLETION_COUNTER_REG_OFFSET`
  - `CC_DSCRPTR_QUEUE_SRAM_SIZE_REG_OFFSET`
  - `CC_DSCRPTR_QUEUE_WORD{0..5}_REG_OFFSET`
  - `CC_DSCRPTR_QUEUE_WATERMARK_REG_OFFSET`
  - `CC_DSCRPTR_QUEUE_CONTENT_REG_OFFSET`
- Bitfield metadata for queue words, for example:
  - `CC_DSCRPTR_QUEUE_WORD1_DIN_DMA_MODE_BIT_SHIFT/SIZE`
  - `CC_DSCRPTR_QUEUE_WORD3_DOUT_LAST_IND_BIT_SHIFT/SIZE`
  - `CC_DSCRPTR_QUEUE_WORD4_CIPHER_MODE_BIT_SHIFT/SIZE`
  - `CC_DSCRPTR_QUEUE_WORD5_DIN_ADDR_HIGH_BIT_SHIFT/SIZE`
- AXI monitor registers:
  - `CC_AXIM_MON_COMP_REG_OFFSET`
  - `CC_AXIM_MON_COMP8_REG_OFFSET`
  - `CC_AXIM_MON_ERR_REG_OFFSET`
  - `CC_AXIM_CFG_REG_OFFSET`
  - cache/ACE parameter registers

## Control Flow
- No executable control flow exists in the file.
- `cc_hw_queue_defs.h` derives `GENMASK` values from the queue-word shift/size pairs and uses them inside inline descriptor builders.
- `cc_request_mgr.c` reads queue size/content registers at init and submission time and reads AXI completion counts during interrupt-driven completion processing.

## Dependencies
- Pure macro definitions; runtime consumers need register-access helpers and Linux bitfield macros supplied elsewhere.

## Integration Points
- Descriptor construction in `cc_hw_queue_defs.h` is impossible without this header’s bit positions.
- Queue-depth accounting and completion logic in `cc_request_mgr.c` depend on the queue-content and AXI-monitor fields.
- Any other ccree module that touches queue registers or AXI diagnostics shares this register map.

## Risks
- Queue word field definitions are foundational. A mismatch here cascades into every descriptor built by the driver.
- The queue-size register is read directly and compared to `MIN_HW_QUEUE_SIZE`; if the offset or field interpretation is wrong, the driver may fail init or overrun hardware capacity.
- AXI monitor misdefinition can make completion accounting drift from reality, causing stuck requests or queue corruption.

## Test/Build Signals
- Build-time confidence is low because macro misuse is rarely caught by the compiler.
- Runtime validation includes successful queue initialization, correct descriptor submission, stable completion counts, and sensible AXI error reporting under fault injection.
- Descriptor dumps and queue-depth logging from the request manager are practical diagnostics if these fields are suspected.
