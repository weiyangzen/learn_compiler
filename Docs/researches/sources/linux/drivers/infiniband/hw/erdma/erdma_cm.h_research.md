# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_cm.h

## Purpose
This header declares ERDMA iWARP CM protocol constants, MPA request/reply structures, connection endpoint state, CM work items, socket helper wrappers, and the IWCM-facing CM APIs.

## Important APIs/Data Structures
- MPA constants define revision, key strings, private-data limit, key size, and default header length.
- `struct mpa_rr`, `struct mpa_rr_params`, and `struct erdma_mpa_ext` model MPA request/reply and ERDMA extension data.
- `struct erdma_mpa_info` tracks partially received MPA headers, extension data, private data, and byte counts.
- `enum erdma_cep_state` models idle, listening, connecting, awaiting MPA request/reply, RDMA mode, and closed states.
- `struct erdma_cep` stores endpoint references to IWCM ID, device, socket, QP, listener, timers, work freelist, MPA data, private data, and saved socket callbacks.
- `struct erdma_cm_work` carries delayed work type and CEP pointer.

## Control Flow
The header defines state machines and callback contracts but has no executable flow. Inline helpers wrap socket `getname()` calls for peer and local addresses. Public declarations expose connect, accept, reject, listen creation/destruction, CEP refcounting, work queueing, and CM module init/exit.

## Dependencies
- Includes Linux TCP/socket headers and RDMA IWCM headers.
- Depends on `struct erdma_dev` and `struct erdma_qp` definitions provided through implementation includes.
- The `sk_to_cep()` macro depends on `sk_user_data` being owned by ERDMA while callbacks are installed.

## Integration Points
- `erdma_cm.c` implements this contract.
- `erdma_qp.c` uses CM helpers for QP close and iWARP state transitions.
- `erdma_main.c` registers the public IWCM methods for iWARP protocol devices.

## Risks
- MPA flag constants are stored as big-endian constants; callers must avoid mixing host-endian comparisons.
- The `sk_to_cep()` macro assumes socket callback ownership and is unsafe outside protected callback paths.
- CEP state additions require coordinated updates in `erdma_cm.c` worker logic and QP close handling.

## Test/Build Signals
- Compile-time signal validates that CM implementation and QP/main code agree on prototypes and enum names.
- Runtime signal is visible through iWARP connection establishment, rejection, close, timeout, and listener teardown.
