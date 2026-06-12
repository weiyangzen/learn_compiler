# Research: sources/linux/drivers/net/wireless/ath/ath11k/dbring.h

## Purpose
`dbring.h` declares the direct-buffer ring abstraction used by ath11k firmware modules that DMA data into host buffers. It defines buffer, event, capability, and ring state structures plus setup, refill, release, cleanup, and validation APIs.

## Important APIs and data structures
- `struct ath11k_dbring_element` stores the DMA address and allocated payload pointer for one host buffer.
- `struct ath11k_dbring_data` is passed to module handlers with aligned data, size, WMI metadata, held buffer pointer, and buffer id.
- `struct ath11k_dbring_buf_release_event` packages parsed WMI release fixed parameters, buffer entries, metadata entries, and counts.
- `struct ath11k_dbring_cap` mirrors firmware capability data: pdev id, module id, minimum elements, buffer size, and alignment.
- `struct ath11k_dbring` stores the refill SRNG, IDR and lock, head/tail pointer DMA addresses, buffer sizing, pdev id, event config, and handler callback.
- APIs configure SRNGs and WMI, replenish buffers, handle release events, query capabilities, and clean up buffers/SRNG state.

## Control flow
Callers allocate a module-specific `struct ath11k_dbring`, get capabilities, set event parameters and a handler, set up the SRNG, allocate/refill buffers, and program firmware. Later WMI release events are routed through the generic release API, which invokes the stored handler and replenishes buffers as appropriate. Cleanup releases SRNG and buffer/IDR resources.

## Dependencies
The header includes Linux types, IDR, spinlocks, and `dp.h` for `struct dp_srng`. It references WMI direct-buffer modules and metadata types via the included datapath/WMI dependency chain, and references `struct ath11k` and `struct ath11k_base` from core users.

## Integration points
`cfr.h` embeds `struct ath11k_dbring` in `struct ath11k_cfr`. Spectral support uses the same abstraction. `dbring.c` implements the declared functions, while WMI event paths feed release events into it. Core hardware capability discovery populates `ab->db_caps` for `ath11k_dbring_get_cap()`.

## Risks
The handler callback controls whether buffers are immediately recycled or held; module implementations must return the expected status contract. Capability values from firmware drive allocation size and alignment, so validation matters. The header exposes SRNG and IDR details, allowing misuse if callers bypass the provided lifecycle helpers.

## Test/build signals
Compile users with direct-buffer modules enabled. Runtime validation includes successful DBR capability lookup, WMI DMA ring setup, repeated release/replenish cycles, and clean cleanup with no DMA or IDR leaks.
