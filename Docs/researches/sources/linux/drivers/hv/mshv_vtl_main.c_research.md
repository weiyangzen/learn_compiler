# Research: sources/linux/drivers/hv/mshv_vtl_main.c

## Purpose

`mshv_vtl_main.c` implements the Microsoft Hyper-V VTL driver module. It exposes privileged device interfaces for creating VTL handles, returning execution to lower VTL, mapping per-CPU run/register pages, relaying VMBus SINT messages and event flags, adding lower-VTL memory, and issuing allow-listed hypercalls from userspace. The file is centered on the VTL2/OpenHCL use case where a Linux kernel instance runs at a higher Virtual Trust Level and coordinates execution, memory, interrupts, and messages for VTL0.

## Important APIs and Data Structures

- `/dev/mshv` is registered through `mshv_dev` and supports `MSHV_CHECK_EXTENSION` plus `MSHV_CREATE_VTL`. `MSHV_CREATE_VTL` returns an anonymous inode file using `mshv_vtl_fops`.
- `struct mshv_vtl` stores the module device pointer and VTL identity for the anonymous VTL file.
- `struct mshv_vtl_per_cpu` stores a per-CPU `struct mshv_vtl_run *run` page and optional register page. These pages are exposed through `mshv_vtl_mmap()` and faulted by `mshv_vtl_fault()`.
- `struct mshv_vtl_poll_file` tracks a userspace poll file, wait queue entry, poll table, and target CPU. Wakeups call `mshv_vtl_cancel()` to interrupt a CPU currently returned to lower VTL.
- `struct mshv_vtl_hvcall_fd` owns a per-open hypercall allow bitmap and `init_mutex`; it gates `MSHV_HVCALL` through one-time `MSHV_HVCALL_SETUP`.
- Global VSM state is stored in `mshv_vsm_page_offsets`, `mshv_vsm_capabilities`, and `mshv_has_reg_page`.
- `/dev/mshv_sint` uses `mshv_vtl_sint_ops` for `read`, `poll`, and SINT ioctls: post message, signal event, set eventfd, and pause/unpause the message stream.
- `/dev/mshv_hvcall` exposes direct hypercall setup/call operations to `CAP_SYS_ADMIN` callers.
- `/dev/mshv_vtl_low` exposes lower-VTL physical address mappings through mixed and huge-page fault handlers.

## Control Flow

Module initialization starts in `mshv_vtl_init()`. It registers `/dev/mshv`, initializes the SINT tasklet and wait queue, reads VSM registers with `mshv_vtl_get_vsm_regs()`, configures VSM partition settings with `mshv_vtl_configure_vsm_partition()`, initializes the return-call stub, and installs a custom VMBus ISR through `hv_vtl_setup_synic()`. It then registers `/dev/mshv_sint`, `/dev/mshv_hvcall`, `/dev/mshv_vtl_low`, and a private `mem_dev` used by `devm_memremap_pages()`.

CPU online setup runs through `mshv_vtl_alloc_context()`. Each CPU gets a zeroed run page, may get a register page if intercept-page capabilities are available, and has SynIC SINT registers configured. `mshv_vtl_vmbus_isr()` first handles VTL2-specific VMBus messages and event flags, signaling tasklets or eventfds, then delegates normal processing to `vmbus_isr()`.

Userspace creates a VTL with `MSHV_CREATE_VTL`, then controls it with ioctls on the anonymous file. Register get/set ioctls use `mshv_vtl_get_set_reg()` for locally accessible debug registers and MTRR MSRs, falling back to Hyper-V VP register hypercalls. `MSHV_RETURN_TO_LOWER_VTL` enters `mshv_vtl_ioctl_return_to_lower_vtl()`, disables preemption, services pending guest-mode work, checks the cancel flag, calls `mshv_vtl_return()`, then examines the VP assist page entry reason. Interrupt/intercept reasons either copy an intercept message into the run page or loop until a meaningful exit is available.

SINT message relay is split between interrupt-time detection and file operations. `mshv_vtl_vmbus_isr()` schedules `msg_dpc` when CPU 0 has a message on `VTL2_VMBUS_SINT_INDEX`; the tasklet sets `has_message` and wakes `fd_wait_queue`. `mshv_vtl_sint_read()` uses `smp_call_function_single()` to read and EOM the remote message page on `VMBUS_CONNECT_CPU`, blocking unless nonblocking mode or a masked stream state applies.

The lower-VTL memory path has two parts. `MSHV_ADD_VTL0_MEMORY` creates a generic `dev_pagemap` range for VTL0 PFNs and maps it through `devm_memremap_pages()`. `/dev/mshv_vtl_low` then allows privileged mmap faults to insert mixed PFNs, PMD mappings, or PUD mappings after alignment validation in `can_fault()`.

Cleanup in `mshv_vtl_exit()` deregisters the private memory device and misc devices, removes the custom SynIC/VMBus handler, and deregisters `/dev/mshv`.

## Dependencies

The file depends heavily on Hyper-V architecture and VMBus internals: `asm/mshyperv.h`, `hyperv/hvhdk.h`, `hyperv_vmbus.h`, `mshv.h`, and `mshv_vtl.h`. It uses Linux misc devices, anonymous inodes, eventfd, tasklets, CPU hotplug, wait queues, poll hooks, user-copy helpers, `devm_memremap_pages()`, FPU/debug-register helpers, MTRR MSR definitions, and VM fault insertion APIs. It also calls exported VMBus/SynIC functions such as `hv_setup_vmbus_handler()`, `vmbus_isr()`, `vmbus_signal_eom()`, and Hyper-V hypercall/register helpers.

## Integration Points

- The top-level userspace ABI is in the misc devices `/dev/mshv`, `/dev/mshv_sint`, `/dev/mshv_hvcall`, and `/dev/mshv_vtl_low`.
- VMBus integration occurs by replacing the normal VMBus ISR with `mshv_vtl_vmbus_isr()` while keeping normal VMBus dispatch through `vmbus_isr()`.
- VTL run and register pages are integrated into userspace through mmap offsets that encode CPU and page type.
- Event flag delivery integrates with eventfd through `flag_eventfds[]` under `flag_lock` plus RCU-safe dereference in interrupt context.
- Lower-VTL memory integrates with the memory hotplug/devmap infrastructure through a persistent `dev_pagemap`.
- Register access bridges local x86 state and Hyper-V VP register hypercalls, choosing the local path only for the hard-coded debug/MSR table.

## Risks

- The code explicitly assumes CPU hotplug is unsupported in the target VTL2 environment after initial `cpu_online()` checks. If used in an environment where CPUs can disappear, per-CPU run/register page mappings and poll-file CPU targeting are fragile.
- `mshv_vtl_ioctl_add_vtl0_mem()` intentionally leaves `dev_pagemap` lifetime effectively permanent. That fits the stated VTL0/VTL2 lifecycle, but it is not a general-purpose removable memory mapping model.
- `mshv_vtl_hvcall_call()` allocates input and output pages separately and includes a TODO for confidential VM support, where per-CPU Hyper-V input/output pages may be required.
- Direct hypercall support is protected by `CAP_SYS_ADMIN` and an allow bitmap, but any mistake in the allow map policy gives userspace a powerful host interface.
- Interrupt/message paths mix tasklets, eventfds, RCU, remote CPU calls, and wait queues. Ordering around `has_message`, EOM signaling, and stream masking is a sensitive area for missed wakeups or stale state.
- `mshv_vtl_fault()` returns raw per-CPU kernel pages to userspace via mmap; correctness relies on the offset encoding and capability model around `/dev/mshv`.

## Test and Build Signals

- Build coverage requires Hyper-V, MSHV/VTL headers, x86 debug/MSR support, misc devices, eventfd, memory devmap, and VMBus internals to be enabled consistently.
- Runtime smoke signals include successful misc registration, VSM register reads, VSM partition configuration, CPU hotplug state registration, and successful `/dev/mshv_sint`, `/dev/mshv_hvcall`, and `/dev/mshv_vtl_low` creation.
- Useful functional checks are extension probing, VTL creation, mmap of run/register pages per online CPU, cancel behavior through `MSHV_SET_POLL_FILE`, SINT read/poll behavior, eventfd signaling for flags, and allow-listed hypercall success/failure.
- Error paths should be watched for partial initialization rollback because `mshv_vtl_init()` has a multi-stage registration sequence.
