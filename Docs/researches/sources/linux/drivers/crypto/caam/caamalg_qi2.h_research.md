# Research: sources/linux/drivers/crypto/caam/caamalg_qi2.h

## Purpose
`caamalg_qi2.h` defines the private interface shared by the DPAA2 CAAM queue-interface implementation. It packages device-private topology, per-CPU queue state, request envelopes, and request-specific extended descriptor layouts used by `caamalg_qi2.c`.

## Important APIs/Data Structures
- `struct dpaa2_caam_priv`: global DPSECI driver state containing MC/SEC attributes, queue metadata, congestion notification memory, IOMMU domain, per-CPU state, debugfs root, and cleanup tracking.
- `struct dpaa2_caam_priv_per_cpu`: per-CPU enqueue/dequeue context with NAPI object, dummy netdev, request/response FQIDs, DPIO notification context, dequeue store, and backpointer to the shared private state.
- `struct aead_edesc`, `struct skcipher_edesc`, `struct ahash_edesc`: flexible-array wrappers around DPAA2 scatter-gather tables plus DMA bookkeeping fields.
- `struct caam_flc`: flow-context image containing hardware FLC words and a shared descriptor buffer.
- `enum optype`: indexes flow contexts as `ENCRYPT`, `DECRYPT`, `NUM_OP`.
- `struct caam_request`: generic submission object passed into the queue interface, combining frame-list entries, selected flow context, completion callback, opaque context pointer, edesc pointer, and fallback request storage.
- `int dpaa2_caam_enqueue(struct device *dev, struct caam_request *req)`: sole function prototype exported by this header.

## Control Flow
- This header does not implement logic, but it defines the object graph that request paths rely on:
  - driver probe allocates/fills `dpaa2_caam_priv` and per-CPU `dpaa2_caam_priv_per_cpu`;
  - algorithm code builds `caam_flc` instances and request-specific edesc objects;
  - request submission populates `struct caam_request` and hands it to `dpaa2_caam_enqueue()`;
  - dequeue completion uses the FD address to recover the same `caam_request` and associated edesc.

## Dependencies
- Crypto internals: `<crypto/internal/skcipher.h>`.
- DPAA2/FSL headers: `<soc/fsl/dpaa2-io.h>`, `<soc/fsl/dpaa2-fd.h>`, `"dpseci.h"`.
- Kernel infrastructure: threads, netdevice, compiler attributes.
- Descriptor sizing support from `"desc_constr.h"` for `MAX_SDLEN` and alignment-related constants.

## Integration Points
- Serves as the contract between the DPAA2 transport layer and all request builders in `caamalg_qi2.c`.
- `struct caam_request` is the hand-off format used by AEAD, skcipher, ahash, and synchronous helper flows such as hashed HMAC-key derivation.
- Per-CPU queue state links the crypto code into DPIO/NAPI-based completion handling.

## Risks
- The flexible-array edesc layouts assume `CAAM_QI_MEMCACHE_SIZE` is sufficient for the largest mapped SG table plus metadata; future request-shape growth can overrun this assumption.
- `dpaa2_caam_priv` contains version and queue capability fields that must stay aligned with MC firmware structures; mismatches would break probe-time decisions.
- `struct caam_request` embeds a fallback skcipher request, so request-size calculations in callers must remain consistent with this layout.

## Test/Build Signals
- Build-time signal is straightforward inclusion by `caamalg_qi2.c`; any struct drift typically surfaces as compile errors or request-size issues.
- Runtime validation depends on successful probe, queue binding, and completion callbacks resolving the correct `caam_request`/edesc state.
