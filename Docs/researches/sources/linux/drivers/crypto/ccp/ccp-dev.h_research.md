# Research: sources/linux/drivers/crypto/ccp/ccp-dev.h

## Purpose
This header defines the core CCP device model, queue model, descriptor layout, memory-resource abstractions, and hardware constants shared by the base driver, hardware-version back ends, debugfs support, DMAengine layer, and crypto execution code.

## Important APIs/Data Structures
- Core runtime objects: `struct ccp_device`, `struct ccp_cmd_queue`, `struct ccp_dma_chan`, `struct ccp_dma_desc`, `struct ccp_dma_cmd`.
- Command/data abstractions: `struct ccp_op`, `struct ccp_mem`, `struct ccp_data`, `struct ccp_dma_info`, `struct ccp_dm_workarea`, `struct ccp_sg_workarea`.
- Engine-specific operation unions: `struct ccp_aes_op`, `struct ccp_xts_aes_op`, `struct ccp_des3_op`, `struct ccp_sha_op`, `struct ccp_rsa_op`, `struct ccp_passthru_op`, `struct ccp_ecc_op`.
- Descriptor format for v5 hardware: `struct dword0`, `struct dword3`, `union dword4`, `union dword5`, `struct dword7`, `struct ccp5_desc`.
- Extensible hardware hooks: `struct ccp_actions`.
- Shared prototypes for device add/remove, RNG, DMAengine, queue-thread, debugfs, and command execution helpers.

## Control Flow
The header contains no active runtime flow, but it defines the state machines used elsewhere:
- `struct ccp_device` tracks queued commands, command queues, RNG/DMA/debugfs services, global statistics, LSB/KSB allocation state, and suspend state.
- `struct ccp_cmd_queue` holds per-queue register mappings, free-slot/accounting fields, interrupt state, LSB assignment, and per-engine counters.
- `struct ccp_actions` provides the polymorphic dispatch table that lets `ccp-dev.c` treat v3 and v5 implementations uniformly.

## Dependencies
- Linux device, DMA, DMAengine, IRQ, RNG, waitqueue, bitmap, and SP-device headers.
- `<linux/ccp.h>` users depend on compatible command structure definitions.

## Integration Points
- Included by `ccp-dev.c`, `ccp-dev-v3.c`, `ccp-dev-v5.c`, `ccp-debugfs.c`, and `ccp-dmaengine.c`.
- Provides the low-level vocabulary that `ccp-ops.c` and the crypto layer use to turn requests into hardware commands.
- Exposes hardware-version metadata through `extern const struct ccp_vdata ...`.

## Risks
- This header is a choke point for layout compatibility; changes ripple across all CCP subsystems.
- Many register and bitfield constants encode hardware contracts directly, so mistakes compile cleanly but fail at runtime.
- Queue and DMA structures are highly concurrent and cacheline-sensitive, making incorrect field usage a source of races.

## Test/Build Signals
- Build signals: almost every CCP source file includes this header, so type drift shows up widely.
- Runtime signals derive from users of the declared fields: queue stats, debugfs outputs, DMAengine registration, and command execution all depend on these layouts being correct.
