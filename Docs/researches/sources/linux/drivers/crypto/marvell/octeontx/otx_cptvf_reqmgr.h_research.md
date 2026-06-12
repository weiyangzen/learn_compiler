# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.h

## Purpose
Defines the VF-side request-manager data structures and constants used to submit OcteonTX CPT instructions and track completions.

## Important APIs/Data Structures
- Queue and timing constants define SG limits, queue alignment, request size limit, command timeout, and interrupt coalescing bounds.
- `union otx_cpt_opcode_info`, `struct otx_cptvf_request`, `union otx_cpt_ctrl_info`, and `struct otx_cpt_iq_cmd` model the software-side command format.
- `struct otx_cpt_sglist_component` is the packed SG metadata written into DMA buffers.
- `struct otx_cpt_pending_entry`, `struct otx_cpt_pending_queue`, `struct otx_cpt_req_info`, and `struct otx_cpt_info_buffer` define the in-flight request bookkeeping.
- `do_request_cleanup()` is the shared cleanup helper, and the header declares `otx_cpt_do_request()`, `otx_cpt_dump_sg_list()`, and `otx_cpt_post_process()`.

## Control Flow
- This header is declarative, but its types describe the full submission/completion lifecycle implemented in `otx_cptvf_reqmgr.c`.
- `do_request_cleanup()` is executable inline cleanup code used in both immediate-error and callback-completion paths.

## Dependencies
- Depends on Linux crypto, PCI, and DMA types plus the OcteonTX CPT hardware layout header.
- Included by VF request-manager, VF algorithm, and VF main code.

## Integration Points
- Encodes the interface between request-construction code and the low-level queue/doorbell logic.
- Carries callback arguments and DMA bookkeeping that upper-layer crypto callbacks depend on.

## Risks
- Since `do_request_cleanup()` is inline and centralizes DMA teardown, callers must preserve the ownership model exactly.
- The request structure assumes fixed maximum SG counts and direct access to output IV buffering, constraining extension.

## Test/Build Signals
- Build signal: many VF-side components rely on these structure fields and constants.
- Runtime signals include valid request sizing, correct SG metadata generation, correct timeout/coalescing sysfs bounds, and safe DMA teardown.
