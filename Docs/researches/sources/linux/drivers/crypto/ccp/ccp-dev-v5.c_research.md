# Research: sources/linux/drivers/crypto/ccp/ccp-dev-v5.c

## Purpose
This file implements the CCP version 5 hardware back end. It manages local-storage-block (LSB) allocation, builds v5 command descriptors, configures virtual queues, assigns private/shared LSB regions to queues, handles interrupts, and publishes the v5 action table and device variants.

## Important APIs/Data Structures
- LSB management: `ccp_lsb_alloc`, `ccp_lsb_free`, `ccp_find_lsb_regions`, `ccp_find_and_assign_lsb_to_q`, `ccp_assign_lsbs`.
- Descriptor encoding: `union ccp_function`, `ccp5_do_cmd`, and engine translators `ccp5_perform_aes`, `ccp5_perform_xts_aes`, `ccp5_perform_sha`, `ccp5_perform_des3`, `ccp5_perform_rsa`, `ccp5_perform_passthru`, `ccp5_perform_ecc`.
- Queue/interrupt control: `ccp5_get_free_slots`, `ccp5_disable_queue_interrupts`, `ccp5_enable_queue_interrupts`, `ccp5_irq_bh`, `ccp5_irq_handler`.
- Device lifecycle/configuration: `ccp5_init`, `ccp5_destroy`, `ccp5_config`, `ccp5other_config`.
- Exported metadata: `ccp5_actions`, `ccpv5a`, `ccpv5b`.

## Control Flow
Each `ccp5_perform_*` function zeroes a `struct ccp5_desc`, fills engine/function bits, source/destination pointers, key location, control flags, and LSB context fields, then submits through `ccp5_do_cmd`. `ccp5_do_cmd` copies the descriptor into the coherent queue ring, updates the tail pointer, sets the RUN bit, and optionally waits for an interrupt-driven completion signal. If hardware reports an error it logs the code and forces the head pointer forward to flush the queue.

`ccp5_init` verifies register access, discovers queues, allocates per-queue DMA pools and coherent descriptor rings, requests IRQs, copies the private LSB mask into public registers, configures queue size and base addresses, computes which LSB regions each queue can access, assigns private/shared LSBs, preallocates key/context LSB slots, starts queue threads, enables interrupts, registers the device, RNG, DMAengine, and optional debugfs.

`ccp5_destroy` reverses that setup, disables queue RUN bits and interrupts, unregisters services, stops queue threads, frees the IRQ, and fails queued commands with `-ENODEV`.

## Dependencies
- Linux DMA-coherent allocation, interrupts, kthreads, and bitmap helpers.
- Shared CCP abstractions from `ccp-dev.h`.

## Integration Points
- Selected by `ccp-dev.c` via `struct ccp_vdata`.
- Supplies v5-only features such as DES3 and debugfs integration.
- DMAengine, RNG, and crypto front-end layers all depend on this file’s queue initialization and descriptor execution semantics.

## Risks
- LSB assignment is a constrained resource-allocation problem; assignment failure aborts initialization.
- The code distinguishes private queue-local LSBs from shared public LSBs, so allocation bugs can cause data aliasing across queues.
- `ccp5_destroy` conditionally calls `ccp5_debugfs_destroy` based on `ccp_present()`, which relies on device-list state during teardown and deserves scrutiny in multi-device scenarios.
- Register access returning `0xffffffff` is treated as broken BIOS behavior and stops initialization without hard driver failure.

## Test/Build Signals
- Build signals: exports two v5 variants, one with default public DMA policy and one with `DMA_PRIVATE` plus alternate setup.
- Runtime signals: queue discovery, broken-BIOS notice, LSB assignment errors, interrupt counts, and optional debugfs presence.
- Validation should cover queue bring-up, LSB private/shared allocation, DES3 availability, and operation execution across all supported engines.
