# Research: sources/linux/drivers/crypto/qce/dma.h

## Purpose
Declares QCE DMA-related constants, result-dump structures, DMA resource state, and helper function prototypes used across the Qualcomm Crypto Engine stack.

## Important APIs/Data Structures
- `struct qce_result_dump`: hardware result area containing authentication IV words, byte counters, encryption counter IV, and status words.
- `struct qce_dma_data`: TX/RX DMA channels, aligned result buffer, and ignore buffer.
- Size constants:
  - `QCE_BAM_BURST_SIZE`
  - `QCE_RESULT_BUF_SZ`
  - `QCE_IGNORE_BUF_SZ`
- Function prototypes:
  - `devm_qce_dma_request()`
  - `qce_dma_prep_sgs()`
  - `qce_dma_issue_pending()`
  - `qce_dma_terminate_all()`
  - `qce_sgtable_add()`

## Control Flow
- The core probe path allocates `qce_dma_data` and DMA channels through `devm_qce_dma_request()`.
- Algorithm handlers append `result_buf` to destination SGs and use `qce_dma_prep_sgs()` to arm paired RX/TX channels.
- Completion handlers read back status and IV/tag material from the `qce_result_dump` layout defined here.

## Dependencies
- Requires DMAengine and scatterlist APIs.
- Used by `core.c`, `dma.c`, `sha.c`, `skcipher.c`, and `aead.c`.

## Integration Points
- Encodes the exact memory contract between QCE result dumping hardware and software completion code.
- The buffer sizing constants are shared with AEAD CCM temporary-result handling.

## Risks
- Any mismatch between the hardware dump format and `struct qce_result_dump` would corrupt completion data interpretation.
- Callers assume the result buffer is burst-size aligned/padded through `QCE_RESULT_BUF_SZ`.

## Test/Build Signals
- Build signal is consistent use of these sizes in SG assembly and DMA allocation.
- Runtime signal includes correct IV rollover updates, auth tag retrieval, and status decoding after DMA completion.
