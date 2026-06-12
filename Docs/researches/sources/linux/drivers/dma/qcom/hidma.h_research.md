# Research: sources/linux/drivers/dma/qcom/hidma.h

## Purpose
This header defines the shared software contract between the HIDMA DMAengine front-end, the low-level ring driver, and the debug helpers. It centralizes TRE layout constants, core state structures, and the low-level function prototypes used across the HIDMA implementation.

## Important APIs/Data Structures
- `enum tre_type` defines the hardware transaction types used by the front-end: `HIDMA_TRE_MEMCPY` and `HIDMA_TRE_MEMSET`.
- `struct hidma_tre` represents one low-level transfer request entry reservation, including allocation state, callback data, local TRE image, queued/completion metadata, and error fields.
- `struct hidma_lldev` is the low-level hardware object with TRCA/EVCA mappings, TRE and EVRE rings, pending TRE tracking arrays, handoff FIFO, tasklet, and state for interrupts and channel enablement.
- `struct hidma_desc`, `struct hidma_chan`, and `struct hidma_dev` define the DMAengine-visible descriptor, channel, and device objects used by `hidma.c`.
- Function prototypes expose the complete low-level surface: request/free/status, queue/start, enable/disable/setup/init/uninit, IRQ handlers, transfer parameter programming, pending cleanup, and debug init/uninit.

## Control Flow
- Front-end code allocates `hidma_desc` objects, reserves low-level TRE slots via `hidma_ll_request()`, fills them with `hidma_ll_set_transfer_params()`, and submits them through `hidma_ll_queue_request()` plus `hidma_ll_start()`.
- Interrupts from the platform or MSI path enter the low-level handlers declared here, which in turn update `struct hidma_tre` status and trigger callbacks back into the front-end.
- Debug and teardown code operate over the shared structures in this header, so field layout here directly shapes completion, reset, and observability flows.

## Dependencies
- Pulls in `linux/kfifo.h`, `linux/interrupt.h`, and `linux/dmaengine.h`, reflecting the low-level handoff FIFO, tasklet/IRQ handling, and DMAengine integration.
- Depends on implementation files `hidma.c`, `hidma_ll.c`, and `hidma_dbg.c` to supply the declared functions.
- The structure layout assumes coherent DMA rings and MMIO register blocks defined by the low-level source file.

## Integration Points
- Serves as the ABI inside the driver family: `hidma.c` and `hidma_dbg.c` both dereference `struct hidma_lldev` and `struct hidma_tre` internals defined here.
- Lets the management and debug layers inspect HIDMA runtime state without duplicating definitions.
- Any field changes here cascade into the callback model, debugfs output, and low-level interrupt processing.

## Risks
- This is a tightly coupled private header: many implementation files reach into internal fields instead of using opaque accessors, so structure changes are high-risk.
- `tre_local` over-allocates by one word to simplify alignment/packing, which is easy to misuse if future code assumes exact TRE size semantics.
- The header encodes both front-end and low-level ownership in the same structures, increasing the chance of race-prone cross-layer edits.

## Test/Build Signals
- Build signal: successful compilation of the HIDMA driver family depends on these shared definitions staying consistent across all companion source files.
- Runtime signal: mismatches here would surface as broken ring programming, invalid debugfs output, callback corruption, or IRQ handling failures rather than as independent tests.

