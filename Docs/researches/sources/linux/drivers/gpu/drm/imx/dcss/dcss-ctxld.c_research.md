# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-ctxld.c

## Purpose
This file implements the DCSS context loader, a double-buffered DMA-backed mechanism for batching register writes and committing them safely to hardware.

## Important APIs/Data Structures
- `struct dcss_ctxld_item`: one context-loader write entry containing value and register offset.
- `struct dcss_ctxld`: owns DB, high-priority SB, and low-priority SB buffers for two contexts, DMA addresses, sizes, current context, IRQ state, and lock.
- Public APIs initialize/exit, write entries, arm/kick commits, suspend/resume, check flush state, register completion callbacks, and assert locking.
- Context sizes define separate DB, SB_HP, and SB_LP capacities.

## Control Flow
Init allocates coherent context buffers for two alternating contexts, maps registers, requests the context-loader IRQ, and programs IRQ enables. Writers append entries under spinlock into the current context. `dcss_ctxld_enable()` marks the loader armed; `dcss_ctxld_kick()` starts hardware when armed and not in use, first forcing DPR sysctrl and scaler control writes into the context. The hardware base/count registers are loaded, CTXLD is enabled, the active context flips, and the new context sizes reset. IRQ completion clears `in_use`, optionally invokes the DCSS disable callback, logs errors, and clears status bits. Suspend flushes pending context and disables IRQ.

## Dependencies
- Linux DMA coherent allocation, IRQs, delay/timing helpers, platform IRQs, and spinlocks.
- `dcss-dev.h` for register helpers and submodule callbacks.
- DPR and scaler write hooks are called before each context load.

## Integration Points
- DCSS CRTC arms context loads on atomic enable/flush/disable.
- DPR, scaler, DTG, and SS modules enqueue register writes through this loader.
- Device suspend/resume coordinates context-loader IRQ and pending updates.

## Risks
- Buffer overflow is guarded by `WARN_ON(1)` and dropped writes, which can lead to incomplete hardware state.
- The SB_LP buffer may be moved to follow SB_HP before commit; incorrect sizes can corrupt context memory.
- IRQ error handling only logs and clears status.
- Suspend busy-waits up to 500 ms for in-use completion.

## Test/Build Signals
- Init fails on DMA allocation, ioremap, or IRQ request errors.
- Runtime error IRQs log status and context sizes.
- Lockdep can validate `dcss_ctxld_assert_locked()` callers.
