# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.c

## Purpose
This file is the DMAEngine driver for NXP DPAA2 qDMA hardware exposed as a DPDMAI object on the Management Complex bus. It translates DMAEngine memcpy requests into DPAA2 frame descriptors, enqueues them to request FQIDs through DPIO services, and completes them when response queue notifications arrive.

## Important APIs/Data Structures
- `dpaa2_qdma_alloc_chan_resources()` and `dpaa2_qdma_free_chan_resources()` manage per-channel DMA pools for frame descriptors, frame lists, and source/destination descriptor words.
- `dpaa2_qdma_request_desc()` allocates or reuses a `struct dpaa2_qdma_comp`, the central per-transfer state object.
- `dpaa2_qdma_populate_fd()`, `dpaa2_qdma_populate_first_framel()`, and `dpaa2_qdma_populate_frames()` build the DPAA2 frame-descriptor hierarchy for one memcpy request.
- `dpaa2_qdma_prep_memcpy()` exposes the memcpy preparation API to DMAEngine clients.
- `dpaa2_qdma_issue_pending()` removes the next virt-dma descriptor, moves it onto the channel’s used list, and calls `dpaa2_io_service_enqueue_fq()` on the request FQID.
- DPDMAI/MC setup helpers `dpaa2_qdma_setup()`, `dpaa2_qdma_dpio_setup()`, `dpaa2_dpdmai_bind()`, and `dpaa2_dpdmai_dpio_unbind()` handle object open/get-attributes/queue-discovery/DPIO binding/reset sequences.
- `dpaa2_qdma_fqdan_cb()` is the completion path. It pulls dequeued frames from the response FQID store, matches them against the per-channel used lists by FD address, and completes the corresponding virt-dma cookie.
- `dpaa2_qdma_probe()`, `dpaa2_qdma_remove()`, and `dpaa2_qdma_shutdown()` are the MC bus lifecycle hooks.

## Control Flow
Probe starts by allocating `dpaa2_qdma_priv`, obtaining an MC portal, opening the DPDMAI object, validating its version, discovering request/response FQIDs, setting up DPIO notification contexts and stores, binding response queues to DPIO, enabling the DPDMAI object, creating a fixed `NUM_CH` DMAEngine instance, and registering the DMAEngine device.

Memcpy execution is:
1. `dpaa2_qdma_prep_memcpy()` obtains a `dpaa2_qdma_comp`.
2. It builds an FD pointing at a frame list, whose first entry points at descriptor words and whose next entries point at the source and destination buffers.
3. `vchan_tx_prep()` attaches that completion object to the channel’s virt-dma queue.
4. `dpaa2_qdma_issue_pending()` dequeues the prepared descriptor and enqueues the FD on the channel’s request FQID.
5. When DPIO signals a response FQID notification, `dpaa2_qdma_fqdan_cb()` pulls dequeued FDs, scans channel used lists, matches on FD address, and calls `vchan_cookie_complete()`.

Teardown disables the DPDMAI object, unbinds/reset queues, destroys DPIO stores and registrations, closes the MC handle, frees channels and pools, unregisters DMAEngine, and frees the private objects.

## Dependencies
- Management Complex APIs from `<linux/fsl/mc.h>`.
- DPAA2 I/O services from `<soc/fsl/dpaa2-io.h>`.
- IOMMU detection via `<linux/iommu.h>` to decide whether BMT bypass can remain enabled.
- SoC matching via `<linux/sys_soc.h>` for the LX2160A write-type workaround.
- Virt-dma helper layer from `../virt-dma.h`.
- DPDMAI protocol helpers from `dpdmai.h`/`dpdmai.c`.

## Integration Points
- Registers as an `fsl_mc_driver` for object type `"dpdmai"`.
- Uses DPDMAI queue attributes and DPIO services instead of direct MMIO queue management.
- Exposes `DMA_MEMCPY`, `DMA_SLAVE`, and `DMA_PRIVATE` capabilities through the DMAEngine core.
- Relies on response notifications arriving through DPIO rather than traditional hardware IRQ completion per transfer.

## Risks
- Completion matching is address-based and scans all channels’ `comp_used` lists. If descriptors are reused incorrectly or notifications arrive in unexpected forms, completion could mismatch or degrade.
- `smmu_disable` is a global static flag derived from whether an IOMMU domain exists for the probed device. On multi-instance systems that assumption may be too coarse.
- `dpaa2_qdma_issue_pending()` removes a descriptor from virt-dma before enqueue; on enqueue failure it only moves the completion object to `comp_free`, so the virt-dma-visible retry semantics are limited.
- Shutdown explicitly calls `dpdmai_destroy()`, which is stronger than ordinary remove behavior and assumes ownership of the MC object lifecycle.

## Test/Build Signals
- Build signals include successful linkage against MC bus, DPIO, IOMMU, and virt-dma APIs.
- Runtime signals are successful `dpdmai_open()`, attribute/version checks, DPIO registration, queue binding, DMAEngine registration, enqueue success, and `vchan_cookie_complete()` firing from FQDAN callbacks.
- Error logs around MC commands, DPIO store creation, response dequeues with nonzero status, and descriptor allocation failures are key failure indicators.
