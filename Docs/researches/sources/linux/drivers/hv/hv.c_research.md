# Research: sources/linux/drivers/hv/hv.c

## Purpose
`hv.c` provides low-level Hyper-V runtime support for VMBus: global per-CPU Hyper-V context allocation, host message posting, SynIC page allocation/freeing, SynIC register programming for hypervisor and paravisor paths, timer setup, interrupt enable/disable, pending-event detection, and CPU hotplug cleanup/rebinding.

## Important APIs/Data Structures
- `struct hv_context hv_context` stores per-CPU `struct hv_per_cpu_context` and NUMA CPU allocation masks.
- `hv_init()` allocates per-CPU Hyper-V context.
- `hv_post_message()` formats `struct hv_input_post_message` and issues the appropriate hypercall path.
- `hv_synic_alloc()` and `hv_synic_free()` allocate/free per-CPU SynIC message/event pages and TDX post-message pages.
- `hv_synic_init()` enables hypervisor/paravisor SynIC registers and initializes the legacy Hyper-V stimer.
- `hv_synic_cleanup()` handles CPU offline cleanup, channel rebinding, pending event checks, SynIC disable, and timer cleanup.
- `hv_hyp_synic_enable_regs()` / `hv_hyp_synic_disable_regs()` program SIMP, SIEFP, and SINT registers for the hypervisor-facing SynIC.

## Control Flow
Initialization allocates `hv_context.cpu_context` first, then `hv_synic_alloc()` clears all per-CPU contexts, allocates NUMA masks, initializes message tasklets, and allocates the correct page set depending on paravisor, root partition, and confidential VMBus state. Normal guests allocate hypervisor SynIC pages; confidential VMBus also allocates paravisor SynIC pages.

`hv_synic_init(cpu)` enables paravisor SynIC pages first when confidential VMBus is active, then configures hypervisor SynIC pages and the VMBus SINT vector. It enables interrupts via paravisor or hypervisor depending on confidentiality and initializes the stimer on the VMBus message SINT.

`hv_post_message()` disables local interrupts, selects the correct per-CPU input buffer, fills message metadata and payload, and routes the hypercall through TDX, SNP/GHCB, confidential VMBus paravisor trapping, nested hypercall, or normal hypercall paths. It restores interrupts and returns the Hyper-V status code converted by `hv_result()`.

CPU offline cleanup first refuses to offline the VMBus connect CPU while connected. For other CPUs, it reassigns channels and sub-channels using `hv_pick_new_cpu()`, waits for outstanding event bits to clear on newer protocols, then disables stimer and SynIC state.

## Dependencies
The file depends on `hyperv_vmbus.h`, `<asm/mshyperv.h>`, Hyper-V timer helpers, memory encryption helpers, CPU masks, interrupt APIs, random CPU selection, tasklets, and VMBus connection state from `connection.c`.

## Integration Points
`connection.c` calls `hv_post_message()` for channel protocol messages. `channel_mgmt.c` relies on NUMA masks when assigning performance-channel CPUs. Architecture code overrides or supplies MSR, hypercall, interrupt, isolation, and paravisor helpers. CPU hotplug and VMBus channel CPU reassignment integrate through `vmbus_channel_set_cpu()`.

## Risks
SynIC page encryption status is security- and stability-sensitive; failed encryption transitions intentionally leak pages. The hypervisor/paravisor sequencing is subtle because confidential VMBus uses both page sets and interrupt-control paths. CPU hotplug can fail if channels cannot be rebound or pending event bits do not drain. `hv_post_message()` must be interrupt-safe and must not use encrypted input pages on paths requiring decrypted memory.

## Test/Build Signals
Signals include successful VMBus interrupt delivery, per-CPU online/offline tests, `vmbus_irq` enable/disable behavior, SynIC page allocation failures, CoCo SNP/TDX boot tests, root partition paths, nested Hyper-V paths, and channel rebinding during CPU hot-remove. Build coverage requires Hyper-V timer and architecture helper declarations.
