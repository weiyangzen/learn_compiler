# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf.h

## Purpose
Defines the VF-private runtime state and queue bookkeeping for the OcteonTX CPT Virtual Function driver.

## Important APIs/Data Structures
- `struct otx_cpt_cmd_chunk`, `struct otx_cpt_cmd_queue`, and `struct otx_cpt_cmd_qinfo` model the ring of DMA-coherent instruction chunks.
- `struct otx_cpt_pending_qinfo` wraps per-queue completion tracking state defined in `otx_cptvf_reqmgr.h`.
- `struct otx_cptvf_wqe` and `struct otx_cptvf_wqe_info` wrap tasklet-based bottom-half processing.
- `struct otx_cptvf` holds device readiness flags, VF identity, queue configuration, BAR mapping, IRQ affinity masks, pending/command queues, and mailbox handshake flags.
- Declares VF mailbox helpers and `otx_cptvf_write_vq_doorbell()`.

## Control Flow
- `otx_cptvf_main.c` allocates and initializes `struct otx_cptvf`.
- `otx_cptvf_mbox.c` mutates mailbox-related fields such as `pf_acked`, `pf_nacked`, `vfid`, `vftype`, and `vfgrp`.
- `otx_cptvf_reqmgr.c` consumes queue and pending structures to submit and retire crypto work.

## Dependencies
- Includes shared mailbox definitions and the request-manager header.
- Depends on kernel PCI, interrupt, and list infrastructure.

## Integration Points
- This header is the shared VF state boundary between probe/interrupt code, mailbox negotiation, request submission, and algorithm registration.

## Risks
- The driver currently hardcodes one queue per VF in several macros, so structure changes for multi-queue support would ripple broadly.
- Mailbox flags are simple booleans polled by synchronous waits, which makes sequencing assumptions visible in the shared state.

## Test/Build Signals
- Build signal: all VF-side OcteonTX sources include this header.
- Runtime signals include successful queue allocation, device-ready state transitions, mailbox ACK/NACK handling, and bottom-half processing through the stored tasklet structures.
