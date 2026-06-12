# Research: sources/linux/include/crypto/internal/engine.h

## Purpose
This header exposes internal fields for the crypto engine framework, which serializes and schedules crypto requests for hardware drivers.

## Important APIs and Data Structures
`ENGINE_NAME_LEN` limits engine thread names. `struct crypto_engine` tracks host device, queue, queue lock, request pump state, busy/cur_req flags, kthread worker, request list, retry support, and algorithm-specific pump callbacks inherited from public engine APIs.

## Control Flow
Drivers create an engine, enqueue requests, and a kthread worker pumps queued requests into hardware. Completion paths clear busy state and schedule the next request. Retry and stop flags coordinate hardware availability and teardown.

## Dependencies
The header depends on `crypto/algapi.h`, public `crypto/engine.h`, kthread workers, spinlock types, and Linux type definitions.

## Integration Points
Hardware crypto drivers use this structure behind the public engine API to implement queued skcipher, AEAD, ahash, akcipher, or other request processing. The engine sits between crypto API request submission and device-specific DMA/register programming.

## Risks
Queue locking and pump state must be correct to avoid lost requests or double completions. Teardown must stop the worker while no request is still owned by hardware. Engine users must preserve callback ordering and error propagation.

## Test and Build Signals
Signals include hardware-driver builds, request queue stress tests, concurrent submission/completion tests, module unload while idle and busy, and lockdep-clean engine operation.
