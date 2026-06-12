# Research: sources/linux/drivers/gpu/host1x/job.c

## Purpose
Implements host1x job allocation, command/gather recording, buffer pinning, relocation patching, optional firewall validation, unpinning, and debug dumps.

## Important APIs/data structures
`host1x_job_alloc()`, `host1x_job_get/put()`, `host1x_job_add_gather()`, `host1x_job_add_wait()`, `host1x_job_pin()`, `host1x_job_unpin()`, and `host1x_job_dump()` operate on public `struct host1x_job` plus local gather/wait/unpin records.

## Control flow
Allocation reserves one contiguous object for job metadata, relocations, unpin records, commands, and DMA address arrays. Pinning maps relocation targets and gathers, optionally copies gathers into a host-owned command buffer for firewall validation, patches relocations, and publishes DMA addresses. The firewall decodes opcodes, validates class/register access, and ensures address-register writes have matching relocations. Unpin releases IOMMU mappings, BO pins/references, and copied gather memory.

## Dependencies
Depends on host1x buffer-object APIs, DMA/IOMMU/IOVA mapping, scatterlists, opcode semantics, syncpoint references, dma_fence cleanup, and client-provided firewall callbacks.

## Integration points
Clients build jobs, pin them before `host1x_job_submit()`, and CDMA cleanup unpins them after syncpoint completion. Channel hardware consumes the command list and patched gather addresses.

## Risks
Integer overflow checks, relocation matching, SG-to-contiguous mapping, and firewall validation are security-critical. Error paths must unpin partially mapped resources exactly once.

## Test/build signals
Signals include successful firewall-enabled and firewall-disabled submissions, no invalid gather/relocation errors, clean unpin on failures, and useful debug dumps during timeout recovery.
