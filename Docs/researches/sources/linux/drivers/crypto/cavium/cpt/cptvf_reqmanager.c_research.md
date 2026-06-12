# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf_reqmanager.c

## Purpose
- Translates high-level CPT VF requests into DMA-mapped gather/scatter buffers and hardware instructions, manages the pending queue, and performs completion-time cleanup.

## Important APIs/Data Structures
- SG setup helpers: `setup_sgio_components()` and `setup_sgio_list()`.
- Submission and cleanup helpers: `send_cpt_command()`, `do_request_cleanup()`, `do_post_process()`, `process_pending_queue()`, and `get_free_pending_entry()`.
- Public entry points: `process_request()`, `vq_post_process()`, and `cptvf_do_request()`.
- Uses `struct cpt_info_buffer` and `struct cpt_request_info` as the per-request state carriers.

## Control Flow
- `cptvf_do_request()` first checks device readiness and validates that SE/AE request type matches the VF type.
- `process_request()` allocates an info buffer, builds gather/scatter metadata, allocates a completion result buffer, fills a `struct cpt_vq_command` and `union cpt_inst_s`, reserves one pending-entry slot, timestamps it, and submits the instruction with `send_cpt_command()`.
- DONE interrupt tasklets eventually call `vq_post_process()`, which runs `process_pending_queue()` to inspect the oldest pending entries in order, detect success/fault/software-error/timeout, invoke callbacks, and free all DMA mappings and temporary buffers.

## Dependencies
- Depends on VF queue state from `cptvf.h`, request format definitions from `request_manager.h`, and crypto-facing request producers in `cptvf_algs.c`.
- Uses Linux DMA mapping, jiffies/time macros, locks, and allocation APIs.

## Integration Points
- Sits directly between the VF crypto algorithms and the hardware queue programmed by `cptvf_main.c`.
- Completion handling is driven by DONE interrupts but also opportunistically polled when the pending threshold is exceeded or the queue appears full.

## Risks
- `setup_sgio_components()` has a cleanup bug: on DMA-map failure it unmaps `list[i]` inside a loop over `j`, not `list[j]`, which can leak or mis-unmap mappings.
- The code allocates and frees many transient buffers per request, so error paths are sensitive to partial initialization state.
- Pending queue processing stops on certain timeout/error cases after one entry, which can delay cleanup of later completions.

## Test/Build Signals
- Build signal: must link with VF main and algorithm code and expose `cptvf_do_request()`.
- Runtime signal: successful async crypto requests depend on correct DMA mapping, command ring writes, completion polling, and callback delivery from this file.
